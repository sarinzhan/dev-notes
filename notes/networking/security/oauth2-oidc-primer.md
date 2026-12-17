---
title: OAuth 2.0 and OpenID Connect primer
tags: [oauth2, oidc, security, tokens, jwt]
learned: 2026-12-17
---
## TL;DR
**OAuth 2.0** (RFC 6749) is about *authorization*: an application gets an **access token** to call an API on a user's behalf without ever seeing the user's password. **OpenID Connect (OIDC)** is a thin layer on top that adds *authentication*: an **ID token** tells the application who the user is. The ID token is for the app that logged the user in; the access token is for APIs. User logins use the authorization code flow with PKCE, machines use client credentials, and an API validates a JWT locally with the issuer's public keys. This is the protocol background for [[keycloak-server-administration]]; the wider authN/authZ map is in [[authentication-vs-authorization]].

## Key points

### OAuth 2.0 vs OpenID Connect
| | OAuth 2.0 | OpenID Connect |
|---|---|---|
| Answers | "May this app call this API?" | "Who logged in?" |
| Main output | access token | ID token (plus the access token) |
| Token audience | the API (resource server) | the app (client) |
| Turned on by | any request to the authorization server | including `openid` in the requested scopes |
| Extras | scopes, refresh tokens | UserInfo endpoint, discovery, standard claims, logout |

- Keycloak implements both, so in practice every login is an OIDC login that also yields an OAuth access token. Never send an ID token to an API as a bearer token.
- SAML 2.0 is an older XML-based alternative to OIDC for login; Keycloak supports it, but new Java apps should use OIDC.

### The four roles
| OAuth role | Meaning | In a Keycloak + Spring system |
|---|---|---|
| Resource owner | the person who owns the data and can grant access | the end user |
| Client | the application that wants access | a Spring app using `oauth2Login()` or `oauth2Client()`; a Keycloak *client* |
| Authorization server | authenticates the user and issues tokens | Keycloak (one realm) |
| Resource server | the API that accepts access tokens | a Spring app using `oauth2ResourceServer()` |

- One Java app can play two roles: a BFF is a *client* toward Keycloak and calls APIs; an API that calls another API is a *resource server* that also acts as a *client*.
- **Front channel:** messages passed through the user's browser via redirects (visible to the browser, can be tampered with). **Back channel:** direct server-to-server HTTPS calls (e.g. the app calling the token endpoint). Secrets and tokens travel here.

### Authorization code flow with PKCE
The flow behind every user login with Spring's `oauth2Login()` and Keycloak. The browser only carries a one-time code; tokens move server to server.
1. The user opens the app and clicks "Log in".
2. The app creates `state`, `nonce` and a `code_verifier`, and redirects the browser to the authorization endpoint with `client_id`, `redirect_uri`, `scope=openid …`, `state`, `nonce` and `code_challenge` (S256 hash of the verifier).
3. The user logs in on the Keycloak page (password, OTP, passkey, external IdP).
4. Keycloak redirects the browser back to `redirect_uri` with a short-lived `code` and the same `state`.
5. The app checks that `state` matches the one it sent.
6. Over the back channel, the app POSTs the `code`, the `code_verifier` and its client credentials to the token endpoint.
7. Keycloak checks the verifier against the challenge and the client secret, and returns access, ID and refresh tokens.
8. The app validates the ID token (signature, `iss`, `aud`, `nonce`) and starts its own session for the user.
9. The app calls an API with `Authorization: Bearer <access_token>`.
10. The API validates the JWT with the realm's public keys.
11. The API returns the data.

- The code from step 4 is useless without the PKCE verifier and client secret sent in step 6. `state` guards the callback against forged requests; `nonce` ties the returned ID token to this login.
- Steps 9–11 repeat for every API call until the access token expires; then the app uses the refresh token at the token endpoint, with no browser involved.

### Grant types: which flow for which app
| Grant | `grant_type` value | User present? | Use for | Keycloak client switch |
|---|---|---|---|---|
| Authorization code + PKCE | `authorization_code` | yes | web apps, BFFs, SPAs, mobile | Standard flow |
| Client credentials | `client_credentials` | no | service-to-service, batch jobs | Service accounts roles |
| Refresh token | `refresh_token` | no (reuses a login) | renewing expired access tokens | always on |
| Device authorization | `urn:ietf:params:oauth:grant-type:device_code` | yes, on another device | TVs, CLIs: show a code, the user approves on a phone | OAuth 2.0 Device Authorization Grant |
| Token exchange (RFC 8693) | `urn:ietf:params:oauth:grant-type:token-exchange` | indirectly | an API calling another API as the user, with a narrower token instead of forwarding the user's token everywhere | Standard token exchange |
| Password (ROPC) | `password` | yes | tests only; deprecated by OAuth 2.1 | Direct access grants |
| Implicit | (response type `token`) | yes | nothing; obsolete and insecure | Implicit flow |

- **Confidential vs public clients:** a confidential client runs on a server and authenticates itself with a secret, a signed JWT (`private_key_jwt`) or mTLS. A public client (browser SPA, mobile app, CLI) cannot keep a secret, so it relies on PKCE alone. Keycloak's *Client authentication* switch sets this.
- **PKCE** (RFC 7636): the client makes a random `code_verifier`, sends its hash (`code_challenge`, method `S256`) with the login redirect, and presents the original verifier when redeeming the code. A stolen code is useless without the verifier. Use PKCE for every client, confidential ones included.
- In Spring, client credentials is `spring-security-oauth2-client` with a `ClientRegistration` and an `OAuth2AuthorizedClientManager`, which fetches, caches and adds the token to `RestClient`/`WebClient` calls.

### Tokens
| Token | Defined by | Audience | Contains | Lifetime in Keycloak (default) |
|---|---|---|---|---|
| Access token | OAuth 2.0 | APIs (resource servers) | subject, scopes, roles, audience | 5 min |
| ID token | OIDC | the client app | who logged in, when, how | 5 min |
| Refresh token | OAuth 2.0 | only the authorization server | opaque to the app; used to get new tokens | up to the SSO session limits |

The token endpoint returns them together as JSON:
```json
{
  "access_token": "eyJhbGciOiJSUzI1NiIsImtpZCI6...",
  "expires_in": 300,
  "refresh_token": "eyJhbGciOiJIUzUxMiIs...",
  "refresh_expires_in": 1800,
  "id_token": "eyJhbGciOiJSUzI1NiIs...",
  "token_type": "Bearer",
  "scope": "openid profile email"
}
```
- APIs receive the access token in `Authorization: Bearer <access_token>`. Whoever holds a bearer token can use it, so it travels only over HTTPS and is never logged.

#### JWT anatomy
Keycloak's tokens are **JWTs** (RFC 7519): three Base64URL parts joined by dots, `header.payload.signature` ([[jwt-authentication]]).
```json
// header
{ "alg": "RS256", "typ": "JWT", "kid": "Xk2..." }

// payload (claims) of an access token
{
  "iss": "https://auth.example.com/realms/demo",
  "sub": "3f8c1e5a-...",
  "aud": ["orders-api", "account"],
  "azp": "web-app",
  "exp": 1765960000, "iat": 1765959700,
  "scope": "openid profile email",
  "preferred_username": "alice",
  "realm_access": { "roles": ["user"] }
}
```

| Standard claim | Meaning |
|---|---|
| `iss` | issuer: who created the token (the realm URL) |
| `sub` | subject: stable user id |
| `aud` | audience: who the token is for |
| `azp` | authorized party: the client that requested it |
| `exp`, `iat`, `nbf` | expiry, issued-at, not-before (seconds since epoch) |
| `scope` | granted scopes |
| `nonce` | ID token only: echoes the login request's nonce (replay protection) |
| `auth_time`, `acr`, `amr` | ID token: when and how strongly the user authenticated |

#### How an API validates a JWT
1. Split the token and read `kid` from the header; accept only algorithms from an allow-list (never `none`).
2. Fetch the realm's public keys from the JWKS endpoint (cached) and verify the signature with the key whose id is `kid`.
3. Check `iss` equals the expected realm URL.
4. Check `exp` / `nbf` against the clock (small skew allowed).
5. Check `aud` contains this API.
6. Only then trust the claims for authorization.

- Spring Security's resource server does steps 1–5 for you; you write step 6 (roles, scopes). Because validation is local, a JWT stays valid until it expires even if the user is logged out. The alternative is an **opaque token** checked per request at the **introspection** endpoint (RFC 7662).

### Scopes, claims and consent
A **scope** is a named permission the client requests (`scope=openid profile orders.read`); a **claim** is a piece of information inside a token (`email`, `roles`). Requested scopes decide which claims end up in the tokens.

| Standard OIDC scope | Adds claims |
|---|---|
| `openid` | required to make it an OIDC request; `sub` and the ID token |
| `profile` | `name`, `given_name`, `family_name`, `preferred_username`, `locale`, … |
| `email` | `email`, `email_verified` |
| `address` | `address` |
| `phone` | `phone_number`, `phone_number_verified` |
| `offline_access` | a long-lived offline refresh token |

- In Keycloak, scopes are **client scopes** and claims are produced by **protocol mappers**. Roles are not a standard OIDC concept; Keycloak adds them with its own `roles` scope.
- **Consent** is the screen "Allow *App* to access your profile?". It matters for third-party apps; for your own apps Keycloak normally skips it (*Consent required* off on the client).

### Discovery, endpoints and logout
OIDC providers publish a **discovery document** at `<issuer>/.well-known/openid-configuration`: a JSON file listing every endpoint URL, supported algorithms and scopes. Spring reads it when you set only `issuer-uri`, which is why that one property is enough.

| Endpoint | Channel | What happens there |
|---|---|---|
| Authorization | front (browser) | user logs in; client receives an authorization code |
| Token | back | client trades a code, refresh token or credentials for tokens |
| UserInfo | back | returns user claims for an access token |
| JWKS | back | public keys to verify token signatures |
| Introspection | back | says whether a token is active, and its claims |
| Revocation | back | invalidates a refresh or access token |
| End session (logout) | front | ends the SSO session, then redirects back |

Logging out of an app is not logging out of Keycloak: the SSO session keeps the user signed in for the next app. OIDC defines three logout styles:
- **RP-initiated logout:** the app redirects the browser to the end-session endpoint with `id_token_hint` and `post_logout_redirect_uri`; Keycloak ends the SSO session.
- **Back-channel logout:** Keycloak POSTs a signed *logout token* to each app's logout URL so they drop their sessions too.
- **Front-channel logout:** the same notification through hidden browser iframes (less reliable; blocked by some browsers' cookie rules).

### Glossary
| Term | Meaning |
|---|---|
| Access token | credential an API accepts; short-lived |
| `acr` | authentication context class: how strongly the user logged in (used for step-up) |
| Audience (`aud`) | who a token is intended for |
| Authorization code | one-time code from the browser redirect, exchanged for tokens |
| Bearer token | a token usable by whoever holds it |
| BFF | backend-for-frontend: a server that keeps tokens and gives the browser only a cookie |
| Claim | a name/value fact inside a token |
| Client | an app registered with the authorization server |
| Confidential / public client | can / cannot keep a secret |
| DPoP | binds a token to a client key, so a stolen token can't be replayed |
| Grant | the method used to obtain tokens |
| ID token | OIDC token describing the logged-in user, for the client |
| Introspection | asking the server whether a token is valid |
| Issuer (`iss`) | the authorization server that created the token (a Keycloak realm URL) |
| JWKS | JSON Web Key Set: the server's public signing keys |
| JWT | signed JSON token format: header.payload.signature |
| Nonce | random value tying an ID token to one login request |
| Opaque token | a random string with no readable content; must be introspected |
| PAR | Pushed Authorization Requests: send login parameters by back channel first |
| PKCE | code verifier/challenge that protects the authorization code |
| Redirect URI | where the authorization server sends the browser back with the code |
| Refresh token | lets the client get new access tokens without a new login |
| Resource server | an API that accepts access tokens |
| Scope | a named permission requested by the client |
| `state` | random value that ties the callback to the request (CSRF protection) |
| `sub` | the user's stable identifier |
| UserInfo | endpoint returning claims about the user |

## Pitfalls
- Sending the ID token to an API as a bearer token: it is meant for the client, its `aud` is the client, and a correct API rejects it.
- Using the implicit flow or the password grant for real users: both are obsolete in OAuth 2.1; use authorization code + PKCE.
- Skipping PKCE because the client is confidential: PKCE also protects confidential clients against code injection.
- Not checking `aud`: a token issued for another API of the same realm is then accepted by yours.
- Treating app logout as Keycloak logout: without RP-initiated logout the SSO session logs the user straight back in.
- Logging bearer tokens or putting them in URLs: anyone who reads the log can use them until they expire ([[api-security-checklist]]).
- Related: [[mtls-and-service-to-service-auth]], [[cookies-sessions-and-cors]].
