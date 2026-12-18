---
title: Keycloak server administration for Java developers
tags: [keycloak, oauth2, oidc, spring-security, iam]
learned: 2026-12-17
---
## TL;DR
Keycloak is an identity and access management server: it logs users in (passwords, OTP, passkeys, external IdPs, LDAP) and issues OIDC/SAML tokens to registered **clients**. Everything an admin sets in a **realm** (roles, groups, client scopes, mappers, flows, timeouts) ends up as claims in the tokens your Java code reads, as request parameters your app sends, or as calls your code makes through `keycloak-admin-client`. This note reads the Server Administration guide from that side and targets Keycloak **26.8.x** (latest patch 26.8.3, Dec 2026); installing and operating the server are out of scope. The protocol background (grants, PKCE, tokens, scopes, logout) is in [[oauth2-oidc-primer]]; the full Spring side (resource server, role converter, login, service calls, tests) is in [[spring-security-keycloak]]; Spring basics are in [[jwt-authentication]] and [[spring-security-basics]].

## Key points

### Core concepts
| Concept | What it is |
|---|---|
| **Realm** | an isolated tenant: its own users, clients, roles, keys, login settings. `master` is only for administering Keycloak itself |
| **Client** | an application or service that asks Keycloak to authenticate users or issue tokens (OIDC or SAML) |
| **User** | an account in a realm, with credentials, attributes and role/group membership |
| **Role** | a named permission. Realm roles are global to the realm; client roles belong to one client; composite roles contain other roles |
| **Group** | a tree of users that share roles and attributes |
| **Client scope** | a reusable set of protocol mappers and role scope mappings attached to clients as default or optional |
| **Protocol mapper** | puts data (claims, roles, attributes) into tokens or SAML assertions |
| **Identity provider** | an external login source (Google, another OIDC/SAML IdP) brokered by Keycloak |
| **User federation** | reads users from an external store such as LDAP or Active Directory |
| **Authentication flow** | the ordered steps (password, OTP, passkey, conditions) a login goes through |
| **Session** | a user's SSO session, plus per-client sessions under it |
| **Organization** | users tied to a business partner or customer, with its own domains and IdPs (B2B / multi-tenant inside one realm) |

#### Feature maturity in 26.8
| Status | Features |
|---|---|
| Newly supported | SCIM API, client secret rotation (two active secrets), multi-cluster v2 / `stateless` |
| Preview | OID4VCI, parameterized scopes, token-exchange delegation, Client Admin API v2 |
| Experimental | OID4VP verifier, mdoc format, Vert.x HTTP client (`http-client:v2`), Operator Helm chart |
| Deprecated | `multi-site` (use `stateless`), `clusterless`, in-memory login failures, volatile sessions, "Full scope allowed" switch, legacy OIDC compatibility switches |
| Removed | Keycloak Realm Operator |

- Enable preview or experimental features with `--features=<name>` (or `--features=preview` for all previews); disable with `--features-disabled=<name>`.

### Realms, users, groups, roles and organizations
Create one realm per isolated user base and keep `master` for administrators only. Inside a realm, roles express permissions, groups assign them in bulk, and organizations model B2B tenants.

#### Realm settings (admin console tabs)
| Tab | Key settings |
|---|---|
| General | display name, frontend URL, unmanaged-attribute policy |
| Login | user registration, forgot password, remember me, email as username, login with email, verify email |
| Email | SMTP host, port, from address, TLS/auth; required for verify-email and password reset |
| Themes | login, account, admin and email themes |
| Keys | active signing keys (RS256 by default), key rotation via providers with priority |
| Events | login and admin event recording, listeners, retention |
| Localization | supported locales, message overrides |
| Security defenses | headers (CSP, X-Frame-Options), brute-force detection |
| Sessions / Tokens | timeouts and lifespans (see *Tokens and sessions*) |
| User profile | declarative attribute schema |

#### Users and the user profile
- The **user profile** is a declarative schema of user attributes: per attribute you set validators (length, pattern, email), who can view or edit it (user, admin), whether it is required, and annotations for the login and account UI.
- Attributes not in the schema are "unmanaged" and disabled by default; enable them per realm only if you need free-form attributes.
- User operations: create, set credentials (a temporary password forces a change at login), assign roles and groups, view sessions, impersonate (needs the `impersonation` role; since 26.8 impersonated tokens always carry an `act` claim), and trigger required actions by email.

#### Roles
| Kind | Where it appears in tokens | Use for |
|---|---|---|
| Realm role | `realm_access.roles` | permissions across many apps (`admin`, `user`) |
| Client role | `resource_access.<clientId>.roles` | permissions specific to one app or API |
| Composite role | expanded to its members | bundles (`manager` includes `user`) |
| Default roles | `default-roles-<realm>` composite, granted to every new user | baseline access |

#### Groups
- Groups form a tree; members inherit the group's role mappings and attributes, and child groups inherit from parents.
- Default groups are joined automatically by new users. Prefer assigning roles to groups, not to individual users.

#### Organizations
Supported since Keycloak 26; one realm serves many customer companies.
- Each organization has members, verified **domains**, attributes, and linked **identity providers**.
- Identity-first login can route users to their organization's IdP by email domain. In 26.8 domain routing moved from the IdP to the domain entity, and one IdP can link to several organizations.
- Add the `organization` client scope to put membership in tokens (an `organization` claim).
- Membership is managed (created through the IdP) or unmanaged (invited or added by admins); new links default to unmanaged in 26.8.
- Organization groups (26.6+) give per-organization group trees.

#### Fine-grained admin permissions (FGAP v2)
- Delegate admin rights without full realm admin, e.g. let a helpdesk group manage users of one group only. Enable "Admin permissions" in realm settings, then define permissions on users, groups, clients and roles under Permissions.

#### For Java developers
| Admin concept | In your Java code |
|---|---|
| Realm | the token issuer `https://<host>/realms/<realm>`; one `issuer-uri` per realm. Several realms → `JwtIssuerAuthenticationManagerResolver.fromTrustedIssuers(...)` |
| User id | `sub` claim (a UUID). Use it as the foreign key in your database, never `preferred_username` or email, which can change |
| User profile attribute | invisible to apps until a **User Attribute** mapper puts it in a token: `jwt.getClaimAsString("department")` |
| Realm role | `realm_access.roles`, a nested claim: needs a custom `Converter<Jwt, Collection<GrantedAuthority>>` |
| Client role | `resource_access.<clientId>.roles`; read only your own API's client entry |
| Group | not in tokens by default. Add a **Group Membership** mapper (claim `groups`, "Full group path" on or off) |
| Organization | `organization` claim when the `organization` scope is requested; use it for tenant scoping in queries |

Read a custom claim in a controller:
```java
@GetMapping("/me")
Map<String, Object> me(@AuthenticationPrincipal Jwt jwt) {
    return Map.of(
        "id", jwt.getSubject(),
        "username", jwt.getClaimAsString("preferred_username"),
        "groups", Optional.ofNullable(jwt.getClaimAsStringList("groups")).orElse(List.of()),
        "orgs", Optional.ofNullable(jwt.getClaim("organization")).orElse(List.of()));
}
```
Manage the same objects with `keycloak-admin-client` (setup in *Admin automation from Java*):
```java
RealmResource realm = keycloak.realm("demo");

// user with a profile attribute, then join a group
var u = new UserRepresentation();
u.setUsername("alice");
u.setEmail("alice@example.com");
u.setEnabled(true);
u.setAttributes(Map.of("department", List.of("finance")));
String userId;
try (Response r = realm.users().create(u)) {
    userId = CreatedResponseUtil.getCreatedId(r);
}
String groupId = realm.groups().groups("accountants", 0, 1).getFirst().getId();
realm.users().get(userId).joinGroup(groupId);

// realm role
RoleRepresentation admin = realm.roles().get("admin").toRepresentation();
realm.users().get(userId).roles().realmLevel().add(List.of(admin));
```
- The attribute must exist in the user profile (or unmanaged attributes must be enabled), otherwise Keycloak rejects or drops it.

### Clients, client scopes and protocol mappers
A client is the registration of one application. Its type, enabled flows and redirect URIs decide which tokens it can get; its client scopes and mappers decide what is inside them.

#### OIDC client settings
| Setting | Meaning |
|---|---|
| Client authentication | on = confidential (has a secret or key); off = public (SPA, mobile, CLI) |
| Standard flow | authorization code (+ PKCE), the default for apps with users |
| Direct access grants | resource-owner password grant; keep off except for tests |
| Implicit flow | legacy; keep off |
| Service accounts roles | client-credentials grant; the client gets a service-account user |
| Standard token exchange | allows the client to exchange tokens (RFC 8693) |
| OAuth 2.0 Device Authorization Grant | for TVs and CLIs |
| OIDC CIBA Grant | decoupled (backchannel) authentication |
| Valid redirect URIs | exact URLs (wildcards only in dev) |
| Valid post logout redirect URIs | allowed targets after logout (`+` = same as redirect URIs) |
| Web origins | CORS origins (`+` = derived from redirect URIs) |
| Front/back-channel logout URL | where Keycloak sends logout notifications |

- Client authentication methods: client secret (rotation in 26.8, up to two active secrets), signed JWT with client secret, signed JWT with private key (`private_key_jwt`), X.509 (mTLS, [[mtls-and-service-to-service-auth]]).
- Advanced settings: PKCE method (`S256`), access-token lifespan override, DPoP binding, PAR requirement.

#### Client scopes
- A client scope bundles protocol mappers and role scope mappings. Assigned to a client as **Default** (always applied) or **Optional** (applied only when the client requests it with `scope=`).
- Built-in scopes: `openid`, `profile`, `email`, `address`, `phone`, `roles`, `web-origins`, `microprofile-jwt`, `offline_access`, `acr`, `basic` (adds `sub`, `auth_time`), `organization`. Realm-level "Default client scopes" are added to every new client.
- The client's **Client scopes → Evaluate** tab previews the exact access token, ID token and UserInfo for any user: the fastest way to debug claims.

#### Common protocol mappers
| Mapper | Adds |
|---|---|
| User Attribute | a user attribute as a claim |
| User Property | a built-in property (username, email) |
| Hardcoded claim | a fixed value |
| Group Membership | group paths, e.g. `groups` |
| User Realm Role / User Client Role | roles under a chosen claim name |
| Audience | an extra `aud` value |
| Audience Resolve | audiences of clients whose roles are in the token |
| Allowed Web Origins | `allowed-origins` claim for CORS |
| Organization Membership | `organization` claim |

- Each mapper has switches for ID token, access token, lightweight access token, UserInfo and token introspection. "Always use lightweight access token" on a client keeps access tokens small; resource servers introspect for details.

#### OIDC endpoints
Base: `https://<host>/realms/<realm>`.

| Endpoint | Path |
|---|---|
| Discovery | `/.well-known/openid-configuration` |
| Authorization | `/protocol/openid-connect/auth` |
| Token | `/protocol/openid-connect/token` |
| UserInfo | `/protocol/openid-connect/userinfo` |
| JWKS | `/protocol/openid-connect/certs` |
| Introspection | `/protocol/openid-connect/token/introspect` |
| Revocation | `/protocol/openid-connect/revoke` |
| End session | `/protocol/openid-connect/logout` |
| Device | `/protocol/openid-connect/auth/device` |
| PAR | `/protocol/openid-connect/ext/par/request` |
| Account console | `/account` |

#### SAML clients and client policies
- SAML: the client ID is the SP entity ID. Key settings: assertion consumer service URLs, name ID format, signing and encryption of documents and assertions, front/back-channel logout. IdP metadata: `/realms/<realm>/protocol/saml/descriptor`. Mappers work like OIDC ones but produce SAML attributes.
- Client policies apply executors (enforce PKCE, require PAR, forbid implicit flow, restrict protocol mappers with the 26.8 `allowed-protocol-mappers` executor) to clients matched by conditions. Use them, or the built-in FAPI profiles, to enforce rules across all clients instead of checking each one.

#### For Java developers
| Your app | Client settings | Spring side |
|---|---|---|
| REST API only | no client needed; create one only to own client roles or be an audience | `spring-boot-starter-oauth2-resource-server`, `issuer-uri` |
| Server-rendered app / BFF | confidential, Standard flow, redirect `{baseUrl}/login/oauth2/code/<registrationId>` | `oauth2-client`, `authorization-grant-type: authorization_code` |
| Batch job / microservice caller | confidential, Service accounts roles only | `oauth2-client`, `authorization-grant-type: client_credentials` |
| CLI tool | public, Device grant | poll the device endpoint, or use the device-code grant in your HTTP client |

- `scope:` in Spring's registration requests **optional** client scopes; default scopes arrive anyway.
- `aud` lists `account` unless you add an **Audience** mapper; Spring's `audiences` property needs it.
- Use **Client scopes → Evaluate** to see the exact token for a user before writing a converter.
- With client-secret rotation (26.8) both the old and new secret work during the grace period; roll your app's secret before the old one expires.
- Lightweight access tokens drop most claims: Java resource servers then need opaque-token introspection to read them.

Create a confidential client with an audience mapper from Java:
```java
var client = new ClientRepresentation();
client.setClientId("billing-job");
client.setProtocol("openid-connect");
client.setPublicClient(false);
client.setServiceAccountsEnabled(true);
client.setStandardFlowEnabled(false);
client.setDirectAccessGrantsEnabled(false);

var audience = new ProtocolMapperRepresentation();
audience.setName("orders-api-audience");
audience.setProtocol("openid-connect");
audience.setProtocolMapper("oidc-audience-mapper");
audience.setConfig(Map.of(
        "included.client.audience", "orders-api",
        "access.token.claim", "true",
        "id.token.claim", "false"));
client.setProtocolMappers(List.of(audience));

String id;
try (Response r = realm.clients().create(client)) {
    id = CreatedResponseUtil.getCreatedId(r);   // internal UUID, not clientId
}
String secret = realm.clients().get(id).getSecret().getValue();
```
- In SAML, Java apps usually rely on Spring Security's `saml2Login()`: register the app's SP metadata as a SAML client and point Spring at the realm's IdP descriptor.

### Authentication
Login behaviour is defined by **authentication flows**: trees of executions (steps) and sub-flows, each marked Required, Alternative, Conditional or Disabled. Copy a built-in flow, edit the copy, then bind it to the realm or override it per client.

#### Built-in flows
| Flow | Used for |
|---|---|
| `browser` | interactive login (cookie, IdP redirector, username/password form, OTP) |
| `direct grant` | password grant on the token endpoint |
| `registration` | self-registration form |
| `reset credentials` | forgot-password |
| `clients` | how confidential clients authenticate |
| `first broker login` | first login through an external IdP (create or link account) |
| `docker auth` | Docker registry protocol |

#### Execution requirements
| Requirement | Effect |
|---|---|
| Required | must succeed |
| Alternative | one alternative at the same level must succeed |
| Conditional | sub-flow runs only if its condition executions are true |
| Disabled | skipped |

- Useful conditions: *Condition – user configured* (user has the credential), *user role*, *level of authentication* (step-up), *client scope*, *user attribute*.

#### MFA and passwordless
- **OTP:** TOTP/HOTP via authenticator apps; policy (algorithm, digits, period) under Authentication → Policies → OTP Policy. The default browser flow already asks for OTP when a user has it configured.
- **WebAuthn / passkeys:** security keys and platform authenticators, as a second factor (*WebAuthn Authenticator*) or passwordless (*WebAuthn Passwordless Authenticator*). Passkeys can also be offered directly on the username form.
- **Recovery codes:** backup codes as an extra second-factor option.
- **Step-up:** map `acr` values to levels (Realm settings → General → ACR to LoA mapping); clients request `acr_values` or a `claims` parameter and Keycloak runs the matching conditional sub-flow.

#### Required actions
- Actions a user must complete at next login: Configure OTP, Update Password, Verify Email, Update Profile, Update Email, Terms and Conditions, Webauthn Register (and the Passwordless variant), Delete Account, Delete Credential.
- "Default action" applies one to every new user. Apps trigger them on demand with `kc_action=<name>` in the auth request (application-initiated actions).

#### Password policy
Authentication → Policies → Password policy.

| Policy | Example |
|---|---|
| Minimum / maximum length | 12 / 64 |
| Digits, Uppercase, Lowercase, Special characters | 1 each |
| Not username / Not email | on |
| Password history | last 5 not reusable |
| Expire password | 365 days |
| Password blacklist | file of banned passwords |
| Regular expression | custom pattern |
| Hashing algorithm / iterations | Argon2 by default (PBKDF2 in FIPS mode) |

#### Brute-force detection and events
- Realm settings → Security defenses → Brute force detection. Modes: lockout permanently, temporarily, or temporarily then permanently. Configure max login failures, wait increment, max wait, failure reset time. From 26.8 login-failure data is stored in the database by default, so lockouts survive restarts and work across clusters.
- Events: turn on user events (LOGIN, LOGIN_ERROR, REGISTER, LOGOUT, CODE_TO_TOKEN, …) and admin events under Realm settings → Events, with an expiration. Ship them elsewhere with an event-listener SPI or read them via the Admin REST API.

#### For Java developers
Authentication happens entirely on Keycloak's pages; your app influences it only through authorization-request parameters and reads the result from token claims.

| You want | Send in the auth request | Check in the token |
|---|---|---|
| Step-up (MFA for a sensitive page) | `acr_values=<level>` (or `claims`) | `acr` claim matches the level |
| Force re-login | `prompt=login` or `max_age=<seconds>` | `auth_time` is recent |
| Skip the login page and use one IdP | `kc_idp_hint=<alias>` | `identity_provider` claim if mapped |
| Let the user set up OTP / passkey / change password | `kc_action=CONFIGURE_TOTP` (or `UPDATE_PASSWORD`, `webauthn-register`, …) | — |
| Preselect a username | `login_hint=<username>` | — |

Add parameters in Spring with an authorization-request customizer:
```java
@Bean
SecurityFilterChain web(HttpSecurity http, ClientRegistrationRepository clients) throws Exception {
    var resolver = new DefaultOAuth2AuthorizationRequestResolver(clients, "/oauth2/authorization");
    resolver.setAuthorizationRequestCustomizer(req -> {
        HttpServletRequest current =
            ((ServletRequestAttributes) RequestContextHolder.currentRequestAttributes()).getRequest();
        if (current.getParameter("stepup") != null) {
            req.additionalParameters(p -> p.put("acr_values", "gold"));
        }
    });
    http.oauth2Login(o -> o.authorizationEndpoint(e -> e.authorizationRequestResolver(resolver)));
    return http.build();
}
```
Enforce the level on the API side, because a client can omit `acr_values`:
```java
@PreAuthorize("authentication.token.claims['acr'] == 'gold'")
public void transferMoney(Transfer t) { ... }
```
- The `acr` value is whatever you named the level in *ACR to LoA mapping*. Password policy, brute-force and OTP settings need no Java code; handle only the resulting errors (e.g. `401` when the user cancels). To audit logins from Java, read stored events with the admin client: `realm.getEvents()` and `realm.getAdminEvents()`.

### Tokens and sessions
An SSO session starts at login and holds one client session per application; tokens are issued from it and die when it ends. Short access tokens plus refresh tokens are the norm; session timeouts set how long a user stays logged in.

#### Token types
| Token | Purpose | Lifetime set by |
|---|---|---|
| ID token | who the user is (for the client) | access token lifespan |
| Access token | bearer credential for APIs | access token lifespan |
| Refresh token | get new tokens without login | SSO session idle / max |
| Offline token | refresh token that survives logout, for long-running jobs (`offline_access` scope) | offline session idle / max |

- All tokens are JWTs signed with the realm's active key (RS256 by default; ES256, PS256, EdDSA and HMAC also available).

#### Default timeouts (Realm settings → Sessions / Tokens)
| Setting | Default |
|---|---|
| Access token lifespan | 5 min |
| Access token lifespan for implicit flow | 15 min |
| SSO session idle | 30 min |
| SSO session max | 10 h |
| Remember-me idle / max | 0 = same as SSO values |
| Offline session idle | 30 days |
| Offline session max limited | off |
| Client login timeout (code lifetime) | 1 min |
| Login timeout | 30 min |
| Login action timeout | 5 min |
| User-initiated action lifespan (email links) | 5 min |
| Admin-initiated action lifespan | 12 h |

- Most of these can be overridden per client under Advanced → Advanced settings.

#### Refresh tokens, sessions, logout
- **Revoke refresh token** (off by default): each refresh token can be used once (or N times with *Refresh token max reuse*). Turn it on for rotation.
- The refresh token expires at the earlier of SSO session idle and SSO session max. Revoke tokens explicitly via the revocation endpoint, the user's Sessions tab, or *Sign out all active sessions*.
- User sessions are stored in the database (persistent sessions, default since 26) and cached in memory, so restarts and rolling upgrades don't log users out. Volatile (memory-only) sessions are deprecated in 26.8. Admins view and end sessions per user, per client, or realm-wide.
- With "Always use lightweight access token" on a client, access tokens carry only essential claims; mappers marked for introspection still appear in the introspection response. Use it when tokens grow too large for headers.

| Logout mechanism | How |
|---|---|
| RP-initiated | app redirects the browser to the end-session endpoint with `id_token_hint` and `post_logout_redirect_uri` |
| Front-channel | Keycloak loads each client's front-channel logout URL in hidden iframes |
| Back-channel | Keycloak POSTs a signed logout token to each client's back-channel URL (needs network access to the app) |
| Admin | end sessions in the console or via the Admin REST API |
| Not-before revocation | invalidate all tokens issued before a timestamp (realm or client), optionally pushed to clients |

#### For Java developers
| Keycloak setting | Effect on your Java app |
|---|---|
| Access token lifespan | how long a revoked or downgraded user can keep calling your API with a JWT. Spring validates JWTs offline, so revocation is invisible until expiry |
| SSO session idle / max | when Spring's OAuth2 client fails to refresh and the user must log in again. Keep your HTTP session timeout no longer than SSO session max |
| Revoke refresh token | each refresh returns a new refresh token; Spring's `OAuth2AuthorizedClientManager` stores it automatically. Don't refresh from two threads with the same token |
| Offline sessions | request scope `offline_access` for jobs that must work after logout; store the offline token encrypted |
| Realm keys / rotation | Spring's `NimbusJwtDecoder` refetches JWKS when it sees an unknown `kid`; keep old keys passive until old tokens expire |
| Back-channel logout URL | point it at Spring's `/logout/connect/back-channel/<registrationId>` (enabled with `oidcLogout().backChannel()`) |
| Lightweight access token | claims move to introspection; use `opaqueToken()` in the resource server |

- Clock skew: Spring accepts tokens up to 60 seconds past `exp` by default (`JwtTimestampValidator`). Keep server clocks in sync rather than raising it.
- When revocation must be immediate (fired employee, stolen token), keep access tokens at 1–5 minutes, or use opaque-token introspection for those endpoints at the cost of one Keycloak call per request.

Session operations from Java:
```java
UserResource user = realm.users().get(userId);
List<UserSessionRepresentation> sessions = user.getUserSessions();
user.logout();                         // ends all of the user's sessions, fires back-channel logout
realm.deleteSession(sessionId, false); // end one session
```
- Ending sessions stops refresh, but access tokens already issued stay valid until they expire.

### Identity brokering and user federation
Brokering lets users log in with an external identity provider while Keycloak still issues your tokens. Federation makes an existing user directory (LDAP, Active Directory) the source of users and passwords.

#### Identity providers (brokering)
| Type | Examples |
|---|---|
| Social | Google, GitHub, Microsoft, Apple, Facebook, GitLab, LinkedIn, … |
| OpenID Connect v1.0 | Azure AD / Entra ID, Okta, another Keycloak |
| SAML v2.0 | ADFS, corporate IdPs |
| Keycloak OpenID Connect | another Keycloak realm with Keycloak-specific defaults |

- Add one under Identity providers; Keycloak shows its redirect URI (`/realms/<realm>/broker/<alias>/endpoint`) to register at the external IdP. For OIDC IdPs, import settings from their discovery URL.

| Setting | Purpose |
|---|---|
| Alias | used in URLs and `kc_idp_hint=<alias>` to skip the login page |
| Sync mode | `import` (only on first login), `force` (update every login), `legacy` |
| Trust email | treat the IdP's email as verified |
| First login flow | default `first broker login`: review profile, then create or link account |
| Post login flow | extra steps after every IdP login (e.g. OTP) |
| Hide on login page | use only via `kc_idp_hint` or organizations |
| Store tokens | keep the IdP's tokens for the app to retrieve later |

- **Mappers** on an IdP copy claims or attributes into user attributes, assign roles or groups based on IdP claims, or set the username. With organizations, an IdP links to one or more organizations and is selected by email domain.
- **Account linking:** if an IdP login matches an existing account by email, the first broker login flow asks the user to confirm by re-authenticating (or by an email link) before linking. Avoid "trust email" plus automatic linking for IdPs that don't verify email, or accounts can be taken over.

#### LDAP / Active Directory federation
User federation → Add LDAP provider.

| Setting | Notes |
|---|---|
| Vendor | Active Directory, Red Hat Directory Server, other |
| Connection URL / bind DN / credential | use `ldaps://` or StartTLS |
| Users DN, username / RDN / UUID LDAP attributes | where and how users are found (`sAMAccountName`, `objectGUID` for AD) |
| Edit mode | `READ_ONLY`, `WRITABLE` (changes written back), `UNSYNCED` (changes stay in Keycloak) |
| Import users | on = copy users into Keycloak's DB; off = query LDAP each time |
| Sync settings | periodic full and changed-users sync |
| Kerberos integration | SPNEGO desktop SSO |

- LDAP **mappers** map attributes (`mail` → `email`), groups (`group-ldap-mapper`), roles (`role-ldap-mapper`), and AD-specific features (`msad-user-account-control-mapper` for password expiry and disabled accounts).
- Password checks always go to LDAP; Keycloak never stores LDAP passwords. Custom stores are added with the User Storage SPI.
- **Kerberos:** a standalone Kerberos provider or the LDAP provider's Kerberos option enables SPNEGO: browsers on the domain log in without a password. Needs a keytab for the Keycloak service principal (`HTTP/auth.example.com@REALM`).

#### For Java developers
Brokering and federation are invisible to your app by design: it always receives Keycloak-issued tokens with Keycloak's `iss` and `sub`, whether the user logged in with a password, Google, Entra ID or LDAP. You don't add a Spring registration per external IdP.
- **Choosing the IdP from the app:** send `kc_idp_hint=<alias>`; for organizations, identity-first login routes by email domain automatically.
- **Knowing how the user logged in:** add a mapper that puts the IdP alias or an IdP claim into the token; nothing is there by default.
- **Calling the external provider's API** (e.g. Microsoft Graph): turn on *Store tokens* on the IdP, grant the user the `broker` client role `read-token`, then GET `/realms/<realm>/broker/<alias>/token` with the user's Keycloak access token.
- **LDAP users** keep a stable Keycloak `sub`; the LDAP DN and GUID sit in user attributes (`LDAP_ENTRY_DN`, `LDAP_ID`). Map them to claims only if your app needs them.
- **Writing to LDAP** from your app goes through Keycloak (admin client or account console); with edit mode `READ_ONLY`, updates are rejected.

```java
UserResource user = realm.users().get(userId);

// which external accounts are linked
List<FederatedIdentityRepresentation> links = user.getFederatedIdentity();

// link an existing Keycloak user to a GitHub account
var link = new FederatedIdentityRepresentation();
link.setIdentityProvider("github");
link.setUserId("12345");          // id at GitHub
link.setUserName("alice-gh");
user.addFederatedIdentity("github", link).close();

// LDAP: where the user came from, and trigger a sync
String providerId = user.toRepresentation().getFederationLink();
realm.userStorage().syncUsers(providerId, "triggerChangedUsersSync");
```

### Admin automation from Java
Everything in the admin console is a call to the Admin REST API under `/admin/realms/{realm}/...`. Java code reaches it through `keycloak-admin-client`; scripts use `kcadm.sh`; whole-realm setups move as JSON exports.

#### Access for your code
Create a confidential client with only Service accounts roles enabled, then give its service account the `realm-management` client roles it needs:

| Role | Allows |
|---|---|
| `view-users`, `query-users` | read and search users |
| `manage-users` | create, update, delete users; reset passwords; manage sessions |
| `view-clients`, `manage-clients` | read / change clients |
| `view-realm`, `manage-realm` | read / change realm settings, roles, export |
| `view-events`, `manage-events` | read events / change event config |
| `realm-admin` | everything in the realm; avoid for apps |

- For narrower rights (only users in one group), use fine-grained admin permissions.

#### keycloak-admin-client
- Released from the separate `keycloak-client` project; it supports the latest few server versions, so its version need not match the server exactly.
```java
Keycloak keycloak = KeycloakBuilder.builder()
        .serverUrl("https://auth.example.com")
        .realm("demo")                                   // realm of the service client
        .grantType(OAuth2Constants.CLIENT_CREDENTIALS)
        .clientId("user-admin")
        .clientSecret(System.getenv("KC_ADMIN_SECRET"))
        .build();

RealmResource realm = keycloak.realm("demo");
```
- The object model mirrors the URL tree: `realm.users()`, `realm.clients()`, `realm.roles()`, `realm.groups()`, `realm.identityProviders()`, `realm.organizations()`, `realm.clientScopes()`, `realm.flows()`. Each returns a JAX-RS resource proxy; `toRepresentation()` reads, `update(rep)` writes.
- `create(...)` returns a `Response`: close it, check for `201`, and get the new id with `CreatedResponseUtil.getCreatedId`. Failures throw `WebApplicationException` subclasses (`NotFoundException`, `ClientErrorException` with status 409 for duplicates).
- As a Spring bean, declare it with `@Bean(destroyMethod = "close")` so the HTTP client is released; its connection settings are your own properties (e.g. `keycloak.admin.*`), the library reads no Spring config. `serverUrl` is the base URL without `/realms`.
- Client-level operations take the client's internal UUID, not its `clientId`: resolve it first with `realm.clients().findByClientId("orders-api").getFirst().getId()`, then `realm.users().get(userId).roles().clientLevel(uuid).add(List.of(role))`.
- A credential with `setTemporary(true)` forces a password change at first login; `realm.users().get(userId).executeActionsEmail(List.of("VERIFY_EMAIL"))` sends a required-actions email (SMTP must be configured).
- It runs on RESTEasy; if that clashes with Jersey or another JAX-RS stack on the classpath, exclude the conflicting provider.
- Every call is an HTTP round trip: cache read-heavy lookups. Before writing custom user-sync code, check whether the SCIM API (supported since 26.8) covers the provisioning.

#### kcadm.sh (Admin CLI)
Useful in CI and setup scripts next to your Java project:
```bash
kcadm.sh config credentials --server https://auth.example.com --realm master --user admin
kcadm.sh create realms -s realm=demo -s enabled=true
kcadm.sh create users -r demo -s username=alice -s enabled=true
kcadm.sh set-password -r demo --username alice --new-password 's3cret' --temporary
kcadm.sh add-roles -r demo --uusername alice --rolename user
kcadm.sh get clients -r demo -q clientId=orders-api --fields id,clientId
```

#### Realm export, import and events
| Method | Use |
|---|---|
| Admin console → Realm settings → Action → Partial export | JSON of realm, optionally with groups, roles and clients (secrets masked) |
| Partial import (console or `realm.partialImport(rep)`) | add or overwrite clients, roles, users in an existing realm |
| Import at startup (`--import-realm`, Testcontainers `withRealmImportFile`) | repeatable dev and test realms |

- Keep a `realm-export.json` in your repo for local development and integration tests ([[testcontainers]]); strip real users and secrets.
```java
List<EventRepresentation> logins = realm.getEvents(
        List.of("LOGIN_ERROR"), null, null, null, null, null, 0, 100);
List<AdminEventRepresentation> changes = realm.getAdminEvents();
```
- Event storage must be enabled under Realm settings → Events. For streaming events to Kafka or a SIEM, Keycloak needs an event-listener extension (Server Developer guide), not polling.

### Authorization Services
Authorization Services move permission decisions out of your Java code into Keycloak: you describe protected **resources** and **scopes**, write **policies** (who), and combine them into **permissions** (what). Use them when permissions must change without redeploying, or are managed by non-developers; otherwise roles plus `@PreAuthorize` are simpler.

#### Model
| Element | Meaning | Example |
|---|---|---|
| Resource server | a confidential client with *Authorization* enabled | `orders-api` |
| Resource | something protected, with URIs, a type and an optional owner | `Order #42`, URI `/orders/*` |
| Scope | an action on a resource | `view`, `edit`, `delete` |
| Policy | a condition on who/when | role `manager`, group `/finance`, time 9–18, client, regex on attribute, aggregate |
| Permission | resource- or scope-based link of resources/scopes to policies | `edit` on `Order` requires `manager` |
| Decision strategy | how multiple policies combine | Unanimous, Affirmative, Consensus |
| Policy enforcement mode | realm-side default | Enforcing, Permissive, Disabled |

- The client's **Authorization → Evaluate** tab answers "can user X do scope Y on resource Z?" without any code.
- A Java app exchanges the user's access token for a **Requesting Party Token (RPT)** at the token endpoint with `grant_type=urn:ietf:params:oauth:grant-type:uma-ticket`. The RPT carries granted permissions in `authorization.permissions` (resource id/name + scopes). With `response_mode=decision` Keycloak returns only allow/deny.

#### Option A: policy enforcer filter (Spring Boot)
Dependency `org.keycloak:keycloak-policy-enforcer` (same major version as the server). Add its servlet filter after Spring's bearer-token filter:
```java
@Bean
SecurityFilterChain api(HttpSecurity http) throws Exception {
    http.authorizeHttpRequests(a -> a.anyRequest().authenticated())
        .oauth2ResourceServer(rs -> rs.jwt(Customizer.withDefaults()))
        .addFilterAfter(new ServletPolicyEnforcerFilter(request -> policyEnforcerConfig()),
                        BearerTokenAuthenticationFilter.class);
    return http.build();
}

private PolicyEnforcerConfig policyEnforcerConfig() {
    try (InputStream in = getClass().getResourceAsStream("/policy-enforcer.json")) {
        return JsonSerialization.readValue(in, PolicyEnforcerConfig.class);
    } catch (IOException e) {
        throw new UncheckedIOException(e);
    }
}
```
```json
{
  "realm": "demo",
  "auth-server-url": "https://auth.example.com",
  "resource": "orders-api",
  "credentials": { "secret": "${env.ORDERS_API_SECRET}" },
  "enforcement-mode": "ENFORCING",
  "paths": [
    { "path": "/actuator/health", "enforcement-mode": "DISABLED" },
    { "path": "/orders/{id}", "methods": [
        { "method": "GET", "scopes": ["view"] },
        { "method": "PUT", "scopes": ["edit"] } ] }
  ]
}
```
- The filter matches the request to a resource by path, asks Keycloak for the needed scopes, and returns 403 when denied.

#### Option B: AuthzClient in your service code
Dependency `org.keycloak:keycloak-authz-client`. For checks inside business logic and for creating per-user resources (e.g. one resource per document, owned by its creator):
```java
AuthzClient authz = AuthzClient.create(new Configuration(
        "https://auth.example.com", "demo", "orders-api",
        Map.of("secret", System.getenv("ORDERS_API_SECRET")), null));

// register a resource owned by the user (Protection API)
var res = new ResourceRepresentation("Order " + orderId, Set.of(new ScopeRepresentation("view"), new ScopeRepresentation("edit")),
        "/orders/" + orderId, "urn:orders:order");
res.setOwner(userId);
res.setOwnerManagedAccess(true);           // owner can share it via the account console
authz.protection().resource().create(res);

// ask for a decision with the user's access token
var request = new AuthorizationRequest();
request.addPermission("Order " + orderId, "edit");
try {
    authz.authorization(userAccessToken).authorize(request);   // throws when denied
} catch (AuthorizationDeniedException e) {
    throw new AccessDeniedException("Not allowed to edit order " + orderId);
}
```
- Costs: each decision is a call to Keycloak (cache RPTs per user for their lifespan), and policies live outside your code review and tests. Keep policy definitions in a realm export under version control.

### Admin setting → Java code lookup
When something in your Java app behaves unexpectedly, find the symptom's admin setting here.

| Admin console location | Setting | Where it shows up in Java / Spring |
|---|---|---|
| Realm settings → General | Frontend URL | token `iss`; must equal Spring `issuer-uri` |
| Realm settings → Keys | active key, algorithm | `kid` / `alg` in JWT header; `jws-algorithms` if not RS256 |
| Realm settings → Tokens | access token lifespan | `exp`; how long revoked access lingers |
| Realm settings → Sessions | SSO session idle / max | when `OAuth2AuthorizedClientManager` refresh fails → re-login |
| Realm settings → User profile | attributes | need a mapper to appear as claims |
| Realm settings → Login | email as username | `preferred_username` equals the email |
| Realm roles / Client → Roles | role names | `realm_access.roles` / `resource_access.<client>.roles` → your authorities converter |
| Groups | membership | `groups` claim only with Group Membership mapper |
| Clients → Settings | client authentication | public vs confidential; `client-secret` in Spring |
| Clients → Settings | valid redirect URIs | `invalid redirect_uri` errors on `oauth2Login` |
| Clients → Settings | web origins | CORS errors from browser apps |
| Clients → Credentials | secret / rotation | `spring.security.oauth2.client.registration.*.client-secret` |
| Clients → Client scopes | default vs optional | optional ones need `scope:` in Spring registration |
| Client scopes → Mappers | Audience mapper | `aud`; Spring `audiences` |
| Clients → Advanced | lightweight access token | claims only via introspection (`opaqueToken()`) |
| Clients → Advanced | back-channel logout URL | Spring `/logout/connect/back-channel/<id>` |
| Clients → Service account roles | roles of the machine user | authorities of client-credentials calls |
| Authentication → Flows | step-up sub-flows | `acr` claim; `acr_values` request param |
| Authentication → Required actions | actions | `kc_action` request param |
| Identity providers | alias | `kc_idp_hint` request param |
| Organizations | membership | `organization` claim (with `organization` scope) |
| Realm settings → Events | event storage | `realm.getEvents()` in admin client |
| Client → Authorization | resources, policies | policy enforcer / `AuthzClient` decisions |

#### Questions to ask your Keycloak admin
- Realm name and public issuer URL for each environment?
- Client ids, and which are confidential?
- Which claims carry roles, groups and tenant, and is an audience mapper on our API?
- Access-token lifespan and SSO session max?
- Back-channel logout URL registered for our app?
- A service-account client with minimal `realm-management` roles for our admin-client code?
- A sanitized realm export we can use in tests?

## Pitfalls
- Using `master` for applications: it mixes Keycloak administrators with your users; keep one realm per user base.
- Storing `preferred_username` or email as the user key: both can change; use `sub`.
- Expecting groups, user attributes or the IdP name in the token without a mapper: nothing appears by default; check **Client scopes → Evaluate** first.
- No Audience mapper on your API: `aud` holds only `account`, and a resource server that checks `audiences` rejects every token.
- "Trust email" + automatic linking for an IdP that does not verify email: account takeover.
- Logging a user out or ending their sessions does not kill access tokens already issued: keep lifespans short or introspect sensitive endpoints.
- Giving an app service account `realm-admin`: a leaked secret then owns the whole realm; grant only the `realm-management` roles it needs.
- Checking step-up only on the client side: a client can skip `acr_values`, so the API must check the `acr` claim.
- Authorization Services add one Keycloak call per decision and move rules out of code review; use them only when permissions must change without a deploy.
- Related: [[oauth2-oidc-primer]], [[authentication-vs-authorization]], [[jwt-authentication]], [[api-security-checklist]], [[workload-identity-and-secret-zero]].
