---
title: Workload identity and the secret zero problem
tags: [security, secrets, vault, kubernetes, identity]
learned: 2026-12-17
---
## TL;DR
A secret manager has a bootstrap problem: to fetch secrets, the app must first authenticate to it, and storing that credential somewhere just moves the problem one step back. This first credential is called **secret zero**. The solution is to replace a stored secret with an **identity that the platform which started the workload vouches for**: a Kubernetes service account token signed by the cluster, a cloud IAM role, a SPIFFE certificate. Vault verifies the identity, maps it to a narrow role and returns short-lived credentials. A stolen identity token is then limited in scope, lifetime and audience.

## Key points
### The problem
- A static Vault token in an environment variable is no better than the DB password in that variable: whoever reads the env gets the token, and the token gets the password ([[secrets-management]]).
- The same idea as a SIM card: the operator writes a key into the card during personalization, and the network trusts the card because the operator issued it. The user never types a password. Here the "operator" is the platform that started the process.

### Kubernetes auth flow
1. The pod runs with `serviceAccountName: kyc-service`. The kubelet mounts a token into it: a **JWT** signed with the cluster's private key ([[jwt-authentication]]).
2. The app (Spring Cloud Vault, `authentication: KUBERNETES`) sends that JWT to Vault's `auth/kubernetes/login` together with a role name.
3. Vault checks the signature with the cluster's **public** key (JWKS) or asks the Kubernetes API (TokenReview), then checks the claims against the role.
4. Vault returns its own token with a narrow policy (`kyc-read`) and a TTL.
5. The app reads `database/creds/kyc-app`; Vault's database engine creates a Postgres role valid for about an hour and revokes it when the lease ends ([[database-security-and-permissions]]).

### Claims Vault checks
| Claim | Value | Why it matters |
|---|---|---|
| `iss` | the cluster's issuer URL | only tokens from this cluster are accepted |
| `sub` | `system:serviceaccount:kyc:kyc-service` | **who** the caller is; bound to namespace + service account in the role |
| `aud` | `vault` | **who the token is for**: it cannot be replayed against other services, and their tokens cannot be used here |
| `exp` | about 1 hour, rotated by the kubelet | a stolen token dies on its own |
| `kubernetes.io` (pod binding) | pod name and UID | the token becomes invalid when the pod is deleted |

### What a stolen token gives
- **Scope**: only the KYC role's policy. Not eSIM's secrets, not Vault admin rights (least privilege).
- **Lifetime**: the token's `exp`, and the DB user it obtains also expires.
- **Audience**: accepted only by Vault.
- **Location**: the token is a file inside the pod. Whoever can read it already controls the pod and could dump the password from memory anyway ([[jvm-process-hardening]]), so the token adds almost no new risk.
- **Visibility**: every login and every read is in Vault's audit log.

### Without Kubernetes: AppRole
- Docker Compose on a VM has no platform that can vouch for the app. Vault's **AppRole** method splits the credential in two: a `role_id` (not secret, can live in config) and a `secret_id` (secret, short TTL, single use, optionally bound to a CIDR).
- The CI deploy job delivers the `secret_id` as a **response-wrapped** token: it can be unwrapped exactly once, so if the app finds it already unwrapped, someone intercepted it, and that is an alarm.
- In the cloud, the AWS, GCP and Azure auth methods use the instance's IAM identity the same way Kubernetes uses the service account.

### Dynamic database credentials
- Each instance gets its own Postgres role with a TTL. A leaked password expires on its own, and the DB logs show which instance used it.
- The lease is renewed while the app runs; when the maximum TTL is reached, the app must switch to new credentials. Keep HikariCP's `maxLifetime` below the credential TTL so old connections are recycled in time.

## Example
```bash
# Vault side: the role only accepts this service account, in this namespace, with aud=vault
vault write auth/kubernetes/role/kyc-service \
  bound_service_account_names=kyc-service \
  bound_service_account_namespaces=kyc \
  audience=vault \
  token_policies=kyc-read \
  token_ttl=1h
```
```yaml
# Pod: a dedicated projected token with audience "vault" (the default token's audience is the API server)
spec:
  serviceAccountName: kyc-service
  containers:
    - name: app
      volumeMounts:
        - name: vault-token
          mountPath: /var/run/secrets/vault
          readOnly: true
  volumes:
    - name: vault-token
      projected:
        sources:
          - serviceAccountToken:
              audience: vault
              expirationSeconds: 3600
              path: token
---
# application.yml: no secret anywhere, only the identity and the role names
spring:
  config:
    import: vault://
  cloud:
    vault:
      uri: https://vault.internal:8200
      authentication: KUBERNETES
      kubernetes:
        role: kyc-service
        service-account-token-file: /var/run/secrets/vault/token
      database:
        enabled: true
        role: kyc-app          # fills spring.datasource.username/password
        backend: database
```

## Pitfalls
- A long-lived Vault root or service token in an env var "for simplicity": secret zero is not solved, only renamed.
- Roles bound to `*` namespaces or service accounts: every pod in the cluster becomes "the KYC service".
- Using the default service account token for Vault: its audience is the Kubernetes API, so a token stolen from Vault traffic also works against the API. Project a separate token with `audience: vault`.
- Vault as a single point of failure at startup: run it highly available, or use Vault Agent with a cache so a restart does not depend on Vault being up that second.
- Related: [[secrets-management]] for where secrets must not be, [[mtls-and-service-to-service-auth]] for certificate-based workload identity.
