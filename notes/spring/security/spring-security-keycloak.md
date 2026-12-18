---
title: Spring Security with Keycloak
tags: [keycloak, spring-security, oauth2, oidc, jwt]
learned: 2026-12-18
---
## TL;DR
A Spring app talks to Keycloak through Spring Security's standard OAuth 2.0 / OIDC support, not through a Keycloak library. Keycloak is the authorization server and issues every token; Spring apps are **resource servers** (validate bearer tokens offline with cached keys), **OAuth2 clients** (log users in, call APIs with a service account), or both. The only Keycloak-specific code is a small converter that turns the nested `realm_access.roles` / `resource_access.<client>.roles` claims into `ROLE_*` authorities. Targets Spring Security 7.2, Spring Boot 4 and Keycloak 26.8 (Dec 2026). The Keycloak side (realms, clients, mappers, timeouts, admin client) is in [[keycloak-server-administration]]; the protocol is in [[oauth2-oidc-primer]].

```anim
keycloak-spring-flows
```

## Key points

### What to use
The old `keycloak-spring-boot-starter` and `keycloak-spring-security-adapter` were deprecated in Keycloak 19 and later removed: they extended `WebSecurityConfigurerAdapter`, which Spring Security also removed. Ignore tutorials with `KeycloakWebSecurityConfigurerAdapter` or `keycloak.*` properties.

| Need | Dependency |
|---|---|
| Protect a REST API with Keycloak tokens | `spring-boot-starter-oauth2-resource-server` |
| Log users into a server-rendered app or BFF | `spring-boot-starter-oauth2-client` |
| Call another API with a service account | `spring-boot-starter-oauth2-client` (client credentials) |
| Create users, assign roles, manage realms from code | `org.keycloak:keycloak-admin-client` (see [[keycloak-server-administration]]) |
| Keycloak Authorization Services (UMA, central policies) | `org.keycloak:keycloak-policy-enforcer` (optional) |

- Spring Security 7 removed `and()` from the `HttpSecurity` DSL: write everything with the lambda DSL.
- Keep Keycloak on the latest 26.x patch; patch releases regularly carry security fixes.

### Keycloak side, in short
- One realm per security domain, one client per application, roles mapped into the access token. Issuer: `http://localhost:8080/realms/demo` (no `/auth` prefix since Keycloak 17); every other endpoint comes from `{issuer}/.well-known/openid-configuration`.
- Client per app type: REST API — often no client at all, or one only to own client roles and be an audience; web app / BFF — confidential, Standard flow, redirect URI `https://app/login/oauth2/code/keycloak`; SPA / mobile — public + PKCE S256, but prefer a BFF; batch job — confidential, Service accounts roles only.
- Realm roles land in `realm_access.roles`, client roles in `resource_access.<clientId>.roles`, both through the default `roles` client scope. If they are missing, check that the scope is assigned and its mappers have "Add to access token" on.
- `aud` usually holds only `account`. For an API to check that a token was meant for it, add an **Audience** mapper (Included Client Audience = the API client) on a scope of the **calling** client.
- Claims you read: `sub` (stable user UUID — use it as the foreign key), `preferred_username`, `email`/`name`, `azp` (client the token was issued to), `aud`, `scope`, roles, `sid` (session id, used by back-channel logout).
- Local server: `docker run -p 8080:8080 -e KC_BOOTSTRAP_ADMIN_USERNAME=admin -e KC_BOOTSTRAP_ADMIN_PASSWORD=admin quay.io/keycloak/keycloak:26.8 start-dev --import-realm`, with realm exports mounted into `/opt/keycloak/data/import`.

### Resource server: protecting an API
Spring needs only `issuer-uri`: it reads the discovery document, downloads the signing keys from JWKS, and on every request checks the signature, `exp`, `nbf` and `iss`.
```yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: http://localhost:8080/realms/demo
          audiences: orders-api          # rejects tokens whose aud lacks it
```
- `issuer-uri` must match the token's `iss` exactly: scheme, host and port. Behind proxies and in Docker (`localhost` vs `keycloak:8080`) this is the most common 401.
- Discovery runs at startup. To start while Keycloak is down, also set `jwk-set-uri`; Spring then defers the call.

```java
@Configuration
@EnableWebSecurity
@EnableMethodSecurity
public class SecurityConfig {

    @Bean
    SecurityFilterChain api(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/actuator/health", "/public/**").permitAll()
                .requestMatchers(HttpMethod.GET, "/orders/**").hasAnyRole("user", "admin")
                .requestMatchers("/admin/**").hasRole("admin")
                .anyRequest().authenticated())
            .oauth2ResourceServer(rs -> rs.jwt(jwt -> jwt
                .jwtAuthenticationConverter(keycloakAuthenticationConverter())))
            .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .csrf(csrf -> csrf.disable());   // stateless bearer-token API only
        return http.build();
    }
}
```

#### Mapping Keycloak roles to authorities
By default Spring maps only the `scope` claim, to `SCOPE_*`. Keycloak nests roles, so the flat `authorities-claim-name` property is not enough; add a converter that keeps the scopes and adds realm roles plus the roles of your own API client as `ROLE_*`:
```java
@Bean
JwtAuthenticationConverter keycloakAuthenticationConverter() {
    var scopes = new JwtGrantedAuthoritiesConverter();   // SCOPE_xxx from "scope"

    Converter<Jwt, Collection<GrantedAuthority>> roles = jwt -> {
        Set<String> names = new HashSet<>();

        Map<String, Object> realm = jwt.getClaimAsMap("realm_access");
        if (realm != null && realm.get("roles") instanceof Collection<?> r) {
            r.forEach(o -> names.add(o.toString()));
        }

        Map<String, Object> resources = jwt.getClaimAsMap("resource_access");
        if (resources != null && resources.get("orders-api") instanceof Map<?, ?> client
                && client.get("roles") instanceof Collection<?> r) {
            r.forEach(o -> names.add(o.toString()));
        }

        return names.stream()
                .map(n -> (GrantedAuthority) new SimpleGrantedAuthority("ROLE_" + n))
                .toList();
    };

    var converter = new JwtAuthenticationConverter();
    converter.setJwtGrantedAuthoritiesConverter(jwt -> {
        List<GrantedAuthority> all = new ArrayList<>(scopes.convert(jwt));
        all.addAll(roles.convert(jwt));
        return all;
    });
    converter.setPrincipalClaimName("preferred_username");   // default is "sub"
    return converter;
}
```
- `hasRole("admin")` looks for `ROLE_admin`. Keycloak role names are case-sensitive.

#### Custom token validation
```java
@Bean
JwtDecoder jwtDecoder(OAuth2ResourceServerProperties props) {
    String issuer = props.getJwt().getIssuerUri();
    NimbusJwtDecoder decoder = JwtDecoders.fromIssuerLocation(issuer);
    OAuth2TokenValidator<Jwt> audience = new JwtClaimValidator<List<String>>(
            JwtClaimNames.AUD, aud -> aud != null && aud.contains("orders-api"));
    decoder.setJwtValidator(new DelegatingOAuth2TokenValidator<>(
            JwtValidators.createDefaultWithIssuer(issuer), audience));
    return decoder;
}
```
- Your own `JwtDecoder` bean switches off Boot's `audiences` property, so add the audience validator yourself.
- In a controller, take the token with `@AuthenticationPrincipal Jwt jwt` and read `jwt.getSubject()`, `jwt.getClaimAsString("preferred_username")`.

#### Variants
- **Several realms (multi-tenant):** `JwtIssuerAuthenticationManagerResolver.fromTrustedIssuers(".../realms/a", ".../realms/b")` and `.oauth2ResourceServer(rs -> rs.authenticationManagerResolver(resolver))`.
- **Opaque tokens / instant revocation:** `.oauth2ResourceServer(rs -> rs.opaqueToken(...))` with `introspection-uri`, `client-id`, `client-secret` under `spring.security.oauth2.resourceserver.opaquetoken`. Costs one Keycloak call per request.
- **WebFlux:** the same with `ServerHttpSecurity`, `ReactiveJwtAuthenticationConverterAdapter` and `@EnableReactiveMethodSecurity`.

### Method security
With the converter in place, standard annotations work; `@EnableMethodSecurity` turns on pre/post annotations.
```java
@Service
class OrderService {

    @PreAuthorize("hasRole('admin')")
    void deleteAll() { }

    @PreAuthorize("hasAuthority('SCOPE_orders.write')")
    Order create(Order o) { ... }

    @PreAuthorize("#customerId == authentication.token.subject or hasRole('support')")
    List<Order> forCustomer(String customerId) { ... }

    @PostAuthorize("returnObject.ownerId == authentication.name")
    Order get(String id) { ... }

    @PostFilter("filterObject.region == principal.claims['region']")
    List<Order> all() { ... }

    @PreAuthorize("@orderAuth.canEdit(authentication, #orderId)")   // bean for rules too big for SpEL
    void edit(String orderId, Order o) { }
}
```
- In SpEL, `authentication` is the `JwtAuthenticationToken`, `authentication.token` and `principal` are the `Jwt`, and `authentication.name` is the principal claim (`sub` unless changed).
- Wrap repeated expressions in a meta-annotation: `@Target(METHOD, TYPE) @Retention(RUNTIME) @PreAuthorize("hasRole('admin')") @interface IsAdmin {}`.
- Role hierarchy: `RoleHierarchyImpl.withDefaultRolePrefix().role("admin").implies("user").build()` as a `static` bean. Keycloak composite roles do the same; choose one place, not both.

| Use | Keycloak concept | Spring check |
|---|---|---|
| What the **user** may do | realm or client role | `hasRole('x')` |
| What the **calling app** may request | client scope (optional) | `hasAuthority('SCOPE_x')` |
| Machine-to-machine permissions | role on the service-account user | `hasRole('x')` |

- A common split: client scopes limit which APIs a client can reach, roles carry business permissions.
- Keycloak Authorization Services (resources, policies, UMA 2.0) through `keycloak-policy-enforcer`: only when non-developers must manage permissions in Keycloak. Roles + method security are simpler and easier to test. Setup is in [[keycloak-server-administration]].

### OAuth2 login: web apps and BFF
`oauth2Login()` runs the authorization-code flow, keeps the tokens server-side in the HTTP session and gives the browser only a session cookie. This is the recommended setup for server-rendered apps and for a backend-for-frontend that serves a SPA.
```yaml
spring:
  security:
    oauth2:
      client:
        provider:
          keycloak:
            issuer-uri: http://localhost:8080/realms/demo
            user-name-attribute: preferred_username
        registration:
          keycloak:
            client-id: web-app
            client-secret: ${KEYCLOAK_CLIENT_SECRET}
            authorization-grant-type: authorization_code
            scope: openid, profile, email
            # redirect-uri defaults to {baseUrl}/login/oauth2/code/{registrationId}
```
- In Keycloak add `http://localhost:8081/login/oauth2/code/keycloak` to Valid redirect URIs and `http://localhost:8081/` to Valid post logout redirect URIs.

```java
@Bean
SecurityFilterChain web(HttpSecurity http, ClientRegistrationRepository clients) throws Exception {
    var logoutHandler = new OidcClientInitiatedLogoutSuccessHandler(clients);
    logoutHandler.setPostLogoutRedirectUri("{baseUrl}/");

    http
        .authorizeHttpRequests(a -> a
            .requestMatchers("/", "/css/**").permitAll()
            .anyRequest().authenticated())
        .oauth2Login(Customizer.withDefaults())
        .logout(l -> l.logoutSuccessHandler(logoutHandler))         // RP-initiated logout
        .oidcLogout(l -> l.backChannel(Customizer.withDefaults())); // Keycloak-initiated logout
    return http.build();
}
```

#### Logout
- **RP-initiated:** `OidcClientInitiatedLogoutSuccessHandler` redirects to Keycloak's end-session endpoint with `id_token_hint`, which ends the Keycloak SSO session too. A plain `/logout` clears only the local session, and the next login is silent.
- **Back-channel:** set the client's Backchannel logout URL to `https://app/logout/connect/back-channel/keycloak`. Keycloak POSTs a logout token when the user logs out elsewhere, and Spring invalidates the matching session. Keycloak must be able to reach the app.

#### PKCE
Public clients use PKCE automatically. For confidential clients, enable it if your version does not already, and set "Proof Key for Code Exchange Code Challenge Method" to `S256` in the client's advanced settings to require it:
```java
var resolver = new DefaultOAuth2AuthorizationRequestResolver(clients, "/oauth2/authorization");
resolver.setAuthorizationRequestCustomizer(OAuth2AuthorizationRequestCustomizers.withPkce());
http.oauth2Login(o -> o.authorizationEndpoint(e -> e.authorizationRequestResolver(resolver)));
```

#### Roles for logged-in users
After login the principal is an `OidcUser` built from the ID token and UserInfo, with only `OIDC_USER` and `SCOPE_*` authorities. To get `ROLE_*`: turn on "Add to ID token" (or "Add to userinfo") on the `roles` scope mappers, then register a mapper bean; `oauth2Login` picks it up automatically:
```java
@Bean
GrantedAuthoritiesMapper keycloakAuthoritiesMapper() {
    return authorities -> {
        Set<GrantedAuthority> mapped = new HashSet<>(authorities);
        authorities.stream()
            .filter(a -> a instanceof OidcUserAuthority)
            .map(a -> ((OidcUserAuthority) a).getIdToken().getClaimAsMap("realm_access"))
            .filter(Objects::nonNull)
            .flatMap(ra -> ((Collection<?>) ra.getOrDefault("roles", List.of())).stream())
            .forEach(r -> mapped.add(new SimpleGrantedAuthority("ROLE_" + r)));
        return mapped;
    };
}
```

#### BFF calling a downstream API
The BFF forwards the user's access token; Spring refreshes it with the refresh token when it expires:
```java
@GetMapping("/api/orders")
List<Order> orders(@RegisteredOAuth2AuthorizedClient("keycloak") OAuth2AuthorizedClient client) {
    return restClient.get().uri("http://orders-api/orders")
            .headers(h -> h.setBearerAuth(client.getAccessToken().getTokenValue()))
            .retrieve().body(new ParameterizedTypeReference<>() {});
}
```
- Or attach tokens automatically with the interceptor below. In a Spring Cloud Gateway BFF the `TokenRelay` filter does it per route.
- Keep CSRF protection on for any session-based app.

### Service-to-service calls
With no user involved (jobs, internal services), use the client-credentials grant: the app authenticates with its own client id and secret and gets a token for its service account. Spring fetches, caches and renews it.
- Keycloak: confidential client, **Service accounts roles** on, roles assigned in the client's Service account roles tab, plus an Audience mapper if the target API checks `aud`.
```yaml
spring:
  security:
    oauth2:
      client:
        provider:
          keycloak:
            issuer-uri: http://localhost:8080/realms/demo
        registration:
          orders-service:
            provider: keycloak
            client-id: billing-job
            client-secret: ${BILLING_JOB_SECRET}
            authorization-grant-type: client_credentials
            scope: orders.read
```
Outside an HTTP request there is no session, so use the service-based manager, then plug it into `RestClient`:
```java
@Bean
OAuth2AuthorizedClientManager authorizedClientManager(
        ClientRegistrationRepository registrations, OAuth2AuthorizedClientService service) {
    var manager = new AuthorizedClientServiceOAuth2AuthorizedClientManager(registrations, service);
    manager.setAuthorizedClientProvider(OAuth2AuthorizedClientProviderBuilder.builder()
            .clientCredentials()
            .refreshToken()
            .build());
    return manager;
}

@Bean
RestClient ordersClient(RestClient.Builder builder, OAuth2AuthorizedClientManager manager) {
    var oauth = new OAuth2ClientHttpRequestInterceptor(manager);
    return builder.baseUrl("http://orders-api").requestInterceptor(oauth).build();
}

// per call: choose the registration
List<Order> orders = ordersClient.get().uri("/orders")
        .attributes(ClientAttributes.clientRegistrationId("orders-service"))
        .retrieve()
        .body(new ParameterizedTypeReference<>() {});
```
- With HTTP service interfaces (`@HttpExchange`), put `@ClientRegistrationId("orders-service")` on the interface or method instead.
- `WebClient`: `ServletOAuth2AuthorizedClientExchangeFilterFunction(manager)` with `setDefaultClientRegistrationId("orders-service")` and `builder.apply(oauth.oauth2Configuration())`. Fully reactive apps use `ServerOAuth2AuthorizedClientExchangeFilterFunction` with a `ReactiveOAuth2AuthorizedClientManager`.

#### Propagating the user's token
| Approach | How | When |
|---|---|---|
| Forward | read `JwtAuthenticationToken` from the `SecurityContext`, set it as the bearer header | both APIs accept the same audience; simplest |
| Token exchange (RFC 8693) | registration with `authorization-grant-type: urn:ietf:params:oauth:grant-type:token-exchange`; enable "Standard token exchange" (Keycloak 26.2+) on the requesting client | downstream needs its own audience or narrower scopes |
| Client credentials | the service's own token | downstream must not act as the user |

### Admin client
`keycloak-admin-client` (user creation, role assignment, sessions) gets its own dedicated service-account client with only the `realm-management` roles it uses, never the master admin. Setup, operations and gotchas are in [[keycloak-server-administration]].

### Testing
Most security tests need no Keycloak: `spring-security-test` puts a fake JWT straight into the security context. A real Keycloak in a container is only for end-to-end checks of realm config, token contents and login flows. More on containers in [[testcontainers]].
```java
@WebMvcTest(OrderController.class)
@Import(SecurityConfig.class)
class OrderControllerTests {

    @Autowired MockMvc mvc;
    @Autowired JwtAuthenticationConverter keycloakConverter;

    @Test
    void anonymousIsRejected() throws Exception {
        mvc.perform(get("/orders")).andExpect(status().isUnauthorized());
    }

    @Test
    void userCanRead() throws Exception {
        mvc.perform(get("/orders").with(jwt()
                .jwt(j -> j.subject("u-1")
                           .claim("preferred_username", "alice")
                           .claim("realm_access", Map.of("roles", List.of("user"))))
                .authorities(keycloakConverter)))      // runs your real role mapping
           .andExpect(status().isOk());
    }

    @Test
    void adminEndpointNeedsAdmin() throws Exception {
        mvc.perform(delete("/admin/orders")
                .with(jwt().authorities(new SimpleGrantedAuthority("ROLE_user"))))
           .andExpect(status().isForbidden());
    }
}
```
- `.authorities(converter)` exercises your Keycloak claim mapping; `.authorities(GrantedAuthority...)` bypasses it. Use the first at least once per converter. `@WebMvcTest` needs no `JwtDecoder`, because the token is never decoded.
- Other helpers: `oauth2Login()` / `oidcLogin()` for login apps, `opaqueToken()` for introspection, `mockJwt()` / `mockOidcLogin()` with `WebTestClient`, `@WithMockUser(roles = "admin")` for method-security unit tests.
- Real Keycloak: `com.github.dasniko:testcontainers-keycloak` — `new KeycloakContainer("quay.io/keycloak/keycloak:26.8").withRealmImportFile("/test-realm.json")`, and set `spring.security.oauth2.resourceserver.jwt.issuer-uri` to `keycloak.getAuthServerUrl() + "/realms/test"` in `@DynamicPropertySource`.
- To fetch a real token in such a test, enable "Direct access grants" (password grant) on a **test** client only. Export the realm with Realm settings → Action → Partial export into `src/test/resources`.

### Spring Boot properties
| Property | Purpose |
|---|---|
| `spring.security.oauth2.resourceserver.jwt.issuer-uri` | realm URL; discovery and `iss` check |
| `...resourceserver.jwt.jwk-set-uri` | JWKS URL; start without contacting Keycloak |
| `...resourceserver.jwt.audiences` | required `aud` values |
| `...resourceserver.jwt.jws-algorithms` | accepted algorithms (default `RS256`) |
| `...resourceserver.jwt.authorities-claim-name` / `authority-prefix` | flat-claim role mapping; not enough for `realm_access.roles` |
| `...resourceserver.jwt.principal-claim-name` | principal name claim |
| `...resourceserver.opaquetoken.introspection-uri` / `client-id` / `client-secret` | opaque-token mode |
| `spring.security.oauth2.client.provider.<id>.issuer-uri` | provider discovery |
| `...client.provider.<id>.user-name-attribute` | principal name for `OidcUser` |
| `...client.registration.<id>.client-id` / `client-secret` | client credentials |
| `...client.registration.<id>.authorization-grant-type` | `authorization_code`, `client_credentials`, `refresh_token`, token exchange |
| `...client.registration.<id>.scope` | requested scopes (`openid` for OIDC login) |
| `...client.registration.<id>.redirect-uri` | override the default redirect |
| `...client.registration.<id>.client-authentication-method` | `client_secret_basic` (default), `client_secret_post`, `private_key_jwt` |

### Production checklist
- Keycloak on HTTPS with a fixed hostname (`KC_HOSTNAME`), started with `start`, not `start-dev`; latest 26.x patch; subscribed to security advisories.
- APIs check `aud` (Audience mapper + `audiences` property or validator).
- Client secrets from a vault or environment, never in Git; consider `private_key_jwt`.
- Exact redirect URIs and Web origins, no wildcards. Direct access grants and implicit flow off. PKCE `S256` required on browser-facing clients.
- Access tokens ≤ 5 minutes, refresh-token rotation on.
- Admin-client service account has only the `realm-management` roles it uses.
- RP-initiated and back-channel logout configured for login apps. Brute-force detection and password policy set on the realm.
- Health endpoints `permitAll`, everything else authenticated by default.

### Troubleshooting
| Symptom | Likely cause | Fix |
|---|---|---|
| 401, `The iss claim is not valid` | token issued via a different URL (`localhost` vs `keycloak:8080`, http vs https behind a proxy) | set Keycloak's hostname so every client sees one issuer; use that URL in `issuer-uri` |
| 401, `The aud claim is not valid` | no Audience mapper | add one for the API client |
| 403 although the user has the role | roles not mapped, or `ROLE_` prefix mismatch | add the converter; check `hasRole` vs `hasAuthority` |
| app fails at startup: cannot reach issuer | discovery runs eagerly | set `jwk-set-uri`, or start Keycloak first |
| `redirect_uri` invalid on login | URI not registered, or proxy rewrites scheme/host | register the exact URI; `server.forward-headers-strategy=framework` behind proxies |
| logout returns to the app but the user is still logged in | only local logout | `OidcClientInitiatedLogoutSuccessHandler` |
| `realm_access` missing in the token | `roles` scope not assigned or mapper not adding to access token | check the client's assigned client scopes |
| login loop in the BFF | session cookie lost (SameSite, several instances without shared session) | Spring Session; check cookie settings |
| `KeycloakWebSecurityConfigurerAdapter` not found | adapters removed | migrate to Spring Security OAuth2 |

- To read a token while debugging, use a local JWT decoder or the realm's UserInfo / introspection endpoint. Never paste production tokens into public websites.

## Example
A complete stateless resource server: dependencies `spring-boot-starter-security` and `spring-boot-starter-oauth2-resource-server`, the YAML above, the `SecurityConfig` and converter above, and a controller that reads the caller:
```java
@RestController
class MeController {

    @GetMapping("/me")
    Map<String, Object> me(@AuthenticationPrincipal Jwt jwt, Authentication auth) {
        return Map.of(
                "id", jwt.getSubject(),                                   // stable UUID
                "username", jwt.getClaimAsString("preferred_username"),
                "email", Objects.toString(jwt.getClaimAsString("email"), ""),
                "authorities", auth.getAuthorities().stream()
                        .map(GrantedAuthority::getAuthority).sorted().toList());
    }
}
```
Calling it with a login token for `alice`, who has realm role `user`, returns something like `["ROLE_default-roles-demo", "ROLE_offline_access", "ROLE_uma_authorization", "ROLE_user", "SCOPE_email", "SCOPE_openid", "SCOPE_profile"]`: Keycloak also puts the realm's default roles into `realm_access.roles`.

## Pitfalls
- Copying old adapter tutorials: `keycloak.*` properties and `KeycloakWebSecurityConfigurerAdapter` no longer exist.
- `issuer-uri` that differs from the token's `iss` by scheme, host or port (Docker service name vs `localhost`, TLS terminated at a proxy): every request is 401.
- Not checking `aud`: any token from the realm, issued to any client, is accepted by your API. Defining your own `JwtDecoder` silently drops the `audiences` property.
- Forgetting the role converter (403 with the right role) or mixing `hasRole('admin')` with `hasAuthority('admin')`.
- Logout that clears only the local session; and expecting logout to revoke access tokens — JWTs validated offline stay valid until `exp`, so keep them short or use introspection where revocation must be instant.
- Related: [[jwt-authentication]], [[spring-security-basics]], [[keycloak-server-administration]], [[oauth2-oidc-primer]], [[testcontainers]].
