---
title: Spring Security с Keycloak
tags: [keycloak, spring-security, oauth2, oidc, jwt]
learned: 2026-12-18
---
## Кратко
Spring-приложение работает с Keycloak через стандартную поддержку OAuth 2.0 / OIDC в Spring Security, а не через библиотеку Keycloak. Keycloak — сервер авторизации (authorization server), он выпускает все токены; Spring-приложения — это **resource server** (проверяют bearer-токены офлайн по кэшированным ключам), **OAuth2-клиенты** (выполняют вход пользователей, вызывают API от имени service account) или и то и другое. Единственный код, специфичный для Keycloak, — небольшой конвертер, который превращает вложенные claims `realm_access.roles` / `resource_access.<client>.roles` в authorities `ROLE_*`. Версии: Spring Security 7.2, Spring Boot 4 и Keycloak 26.8 (декабрь 2026). Сторона Keycloak (realms, клиенты, mappers, таймауты, admin client) — в [[keycloak-server-administration]]; протокол — в [[oauth2-oidc-primer]].

```anim
keycloak-spring-flows
```

## Основное

### Что использовать
Старые `keycloak-spring-boot-starter` и `keycloak-spring-security-adapter` объявили устаревшими в Keycloak 19 и затем удалили: они наследовались от `WebSecurityConfigurerAdapter`, который Spring Security тоже удалил. Игнорируй туториалы с `KeycloakWebSecurityConfigurerAdapter` или свойствами `keycloak.*`.

| Задача | Зависимость |
|---|---|
| Защитить REST API токенами Keycloak | `spring-boot-starter-oauth2-resource-server` |
| Вход пользователей в серверное приложение или BFF | `spring-boot-starter-oauth2-client` |
| Вызвать другой API от имени service account | `spring-boot-starter-oauth2-client` (client credentials) |
| Создавать пользователей, назначать роли, управлять realms из кода | `org.keycloak:keycloak-admin-client` (см. [[keycloak-server-administration]]) |
| Keycloak Authorization Services (UMA, централизованные политики) | `org.keycloak:keycloak-policy-enforcer` (опционально) |

- Spring Security 7 удалил `and()` из DSL `HttpSecurity`: всё пиши через лямбда-DSL.
- Держи Keycloak на последнем патче 26.x; патч-релизы регулярно содержат исправления безопасности.

### Сторона Keycloak, коротко
- Один realm на домен безопасности, один клиент на приложение, роли замаплены в access token. Issuer: `http://localhost:8080/realms/demo` (без префикса `/auth` начиная с Keycloak 17); все остальные endpoints берутся из `{issuer}/.well-known/openid-configuration`.
- Клиент по типу приложения: REST API — часто клиента нет вовсе или он нужен только чтобы владеть client roles и быть audience; веб-приложение / BFF — confidential, Standard flow, redirect URI `https://app/login/oauth2/code/keycloak`; SPA / мобильное — public + PKCE S256, но лучше BFF; batch job — confidential, только Service accounts roles.
- Realm roles попадают в `realm_access.roles`, client roles — в `resource_access.<clientId>.roles`, обе через client scope `roles` по умолчанию. Если их нет, проверь, что scope назначен и у его mappers включено "Add to access token".
- В `aud` обычно только `account`. Чтобы API мог проверить, что токен выпущен для него, добавь **Audience** mapper (Included Client Audience = клиент API) на scope **вызывающего** клиента.
- Claims, которые читаешь: `sub` (стабильный UUID пользователя — используй его как внешний ключ), `preferred_username`, `email`/`name`, `azp` (клиент, которому выдан токен), `aud`, `scope`, роли, `sid` (id сессии, нужен для back-channel logout).
- Локальный сервер: `docker run -p 8080:8080 -e KC_BOOTSTRAP_ADMIN_USERNAME=admin -e KC_BOOTSTRAP_ADMIN_PASSWORD=admin quay.io/keycloak/keycloak:26.8 start-dev --import-realm`, экспорты realm монтируются в `/opt/keycloak/data/import`.

### Resource server: защита API
Spring нужен только `issuer-uri`: он читает discovery-документ, скачивает ключи подписи из JWKS и на каждом запросе проверяет подпись, `exp`, `nbf` и `iss`.
```yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: http://localhost:8080/realms/demo
          audiences: orders-api          # отклоняет токены, в aud которых его нет
```
- `issuer-uri` должен совпадать с `iss` токена в точности: схема, хост и порт. За прокси и в Docker (`localhost` против `keycloak:8080`) это самая частая причина 401.
- Discovery выполняется при старте. Чтобы стартовать при недоступном Keycloak, задай ещё `jwk-set-uri`; тогда Spring откладывает обращение.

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
            .csrf(csrf -> csrf.disable());   // только для stateless API с bearer-токенами
        return http.build();
    }
}
```

#### Маппинг ролей Keycloak в authorities
По умолчанию Spring маппит только claim `scope`, в `SCOPE_*`. Keycloak вкладывает роли, поэтому плоского свойства `authorities-claim-name` недостаточно; добавь конвертер, который сохраняет scopes и добавляет realm roles и роли клиента твоего API как `ROLE_*`:
```java
@Bean
JwtAuthenticationConverter keycloakAuthenticationConverter() {
    var scopes = new JwtGrantedAuthoritiesConverter();   // SCOPE_xxx из "scope"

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
    converter.setPrincipalClaimName("preferred_username");   // по умолчанию "sub"
    return converter;
}
```
- `hasRole("admin")` ищет `ROLE_admin`. Имена ролей в Keycloak чувствительны к регистру.

#### Своя проверка токена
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
- Собственный бин `JwtDecoder` отключает свойство Boot `audiences`, поэтому валидатор audience добавляй сам.
- В контроллере получай токен через `@AuthenticationPrincipal Jwt jwt` и читай `jwt.getSubject()`, `jwt.getClaimAsString("preferred_username")`.

#### Варианты
- **Несколько realms (multi-tenant):** `JwtIssuerAuthenticationManagerResolver.fromTrustedIssuers(".../realms/a", ".../realms/b")` и `.oauth2ResourceServer(rs -> rs.authenticationManagerResolver(resolver))`.
- **Opaque-токены / мгновенный отзыв:** `.oauth2ResourceServer(rs -> rs.opaqueToken(...))` с `introspection-uri`, `client-id`, `client-secret` в `spring.security.oauth2.resourceserver.opaquetoken`. Стоит одного обращения к Keycloak на каждый запрос.
- **WebFlux:** то же самое с `ServerHttpSecurity`, `ReactiveJwtAuthenticationConverterAdapter` и `@EnableReactiveMethodSecurity`.

### Безопасность методов (method security)
Когда конвертер на месте, работают стандартные аннотации; `@EnableMethodSecurity` включает pre/post-аннотации.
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

    @PreAuthorize("@orderAuth.canEdit(authentication, #orderId)")   // бин для правил, слишком сложных для SpEL
    void edit(String orderId, Order o) { }
}
```
- В SpEL `authentication` — это `JwtAuthenticationToken`, `authentication.token` и `principal` — это `Jwt`, а `authentication.name` — claim принципала (`sub`, если не менял).
- Повторяющиеся выражения заворачивай в мета-аннотацию: `@Target(METHOD, TYPE) @Retention(RUNTIME) @PreAuthorize("hasRole('admin')") @interface IsAdmin {}`.
- Иерархия ролей: `RoleHierarchyImpl.withDefaultRolePrefix().role("admin").implies("user").build()` как `static`-бин. Composite roles в Keycloak делают то же самое; выбери одно место, а не оба.

| Что | Понятие Keycloak | Проверка в Spring |
|---|---|---|
| Что может делать **пользователь** | realm или client role | `hasRole('x')` |
| Что может запрашивать **вызывающее приложение** | client scope (опционально) | `hasAuthority('SCOPE_x')` |
| Права machine-to-machine | роль у service-account пользователя | `hasRole('x')` |

- Частое разделение: client scopes ограничивают, к каким API клиент имеет доступ, роли несут бизнес-права.
- Keycloak Authorization Services (ресурсы, политики, UMA 2.0) через `keycloak-policy-enforcer`: только когда права в Keycloak должны вести не разработчики. Роли + method security проще и легче тестируются. Настройка — в [[keycloak-server-administration]].

### OAuth2 login: веб-приложения и BFF
`oauth2Login()` выполняет authorization code flow, хранит токены на сервере в HTTP-сессии и отдаёт браузеру только сессионную cookie. Это рекомендуемая схема для серверных приложений и для backend-for-frontend, который обслуживает SPA.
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
            # redirect-uri по умолчанию {baseUrl}/login/oauth2/code/{registrationId}
```
- В Keycloak добавь `http://localhost:8081/login/oauth2/code/keycloak` в Valid redirect URIs и `http://localhost:8081/` в Valid post logout redirect URIs.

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
        .logout(l -> l.logoutSuccessHandler(logoutHandler))         // выход по инициативе приложения (RP-initiated)
        .oidcLogout(l -> l.backChannel(Customizer.withDefaults())); // выход по инициативе Keycloak
    return http.build();
}
```

#### Выход (logout)
- **RP-initiated:** `OidcClientInitiatedLogoutSuccessHandler` перенаправляет на end-session endpoint Keycloak с `id_token_hint`, и это завершает и SSO-сессию Keycloak. Простой `/logout` очищает только локальную сессию, и следующий вход проходит молча.
- **Back-channel:** задай у клиента Backchannel logout URL `https://app/logout/connect/back-channel/keycloak`. Keycloak POST-ом отправляет logout token, когда пользователь выходит в другом месте, и Spring инвалидирует соответствующую сессию. Keycloak должен иметь сетевой доступ к приложению.

#### PKCE
Public-клиенты используют PKCE автоматически. Для confidential-клиентов включи его, если твоя версия ещё не делает этого сама, и установи "Proof Key for Code Exchange Code Challenge Method" = `S256` в расширенных настройках клиента, чтобы требовать его:
```java
var resolver = new DefaultOAuth2AuthorizationRequestResolver(clients, "/oauth2/authorization");
resolver.setAuthorizationRequestCustomizer(OAuth2AuthorizationRequestCustomizers.withPkce());
http.oauth2Login(o -> o.authorizationEndpoint(e -> e.authorizationRequestResolver(resolver)));
```

#### Роли для вошедших пользователей
После входа принципал — это `OidcUser`, собранный из ID token и UserInfo, только с authorities `OIDC_USER` и `SCOPE_*`. Чтобы получить `ROLE_*`: включи "Add to ID token" (или "Add to userinfo") у mappers scope `roles`, затем зарегистрируй бин-маппер; `oauth2Login` подхватит его автоматически:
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

#### BFF вызывает нижестоящий API
BFF передаёт access token пользователя дальше; Spring обновляет его через refresh token, когда он истекает:
```java
@GetMapping("/api/orders")
List<Order> orders(@RegisteredOAuth2AuthorizedClient("keycloak") OAuth2AuthorizedClient client) {
    return restClient.get().uri("http://orders-api/orders")
            .headers(h -> h.setBearerAuth(client.getAccessToken().getTokenValue()))
            .retrieve().body(new ParameterizedTypeReference<>() {});
}
```
- Или добавляй токены автоматически интерцептором ниже. В BFF на Spring Cloud Gateway то же делает фильтр `TokenRelay` на каждом маршруте.
- В любом приложении с сессиями оставляй защиту от CSRF включённой.

### Вызовы сервис-сервис
Когда пользователя нет (jobs, внутренние сервисы), используй grant client credentials: приложение аутентифицируется своим client id и secret и получает токен для своего service account. Spring получает, кэширует и обновляет его сам.
- Keycloak: confidential-клиент, включены **Service accounts roles**, роли назначены на вкладке Service account roles клиента, плюс Audience mapper, если целевой API проверяет `aud`.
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
Вне HTTP-запроса сессии нет, поэтому используй менеджер на основе сервиса и подключи его к `RestClient`:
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

// на каждый вызов: выбрать registration
List<Order> orders = ordersClient.get().uri("/orders")
        .attributes(ClientAttributes.clientRegistrationId("orders-service"))
        .retrieve()
        .body(new ParameterizedTypeReference<>() {});
```
- С HTTP service interfaces (`@HttpExchange`) вместо этого ставь `@ClientRegistrationId("orders-service")` на интерфейс или метод.
- `WebClient`: `ServletOAuth2AuthorizedClientExchangeFilterFunction(manager)` с `setDefaultClientRegistrationId("orders-service")` и `builder.apply(oauth.oauth2Configuration())`. Полностью реактивные приложения используют `ServerOAuth2AuthorizedClientExchangeFilterFunction` с `ReactiveOAuth2AuthorizedClientManager`.

#### Передача токена пользователя
| Подход | Как | Когда |
|---|---|---|
| Пробросить (forward) | прочитать `JwtAuthenticationToken` из `SecurityContext` и поставить его в bearer-заголовок | оба API принимают одну audience; самый простой |
| Token exchange (RFC 8693) | registration с `authorization-grant-type: urn:ietf:params:oauth:grant-type:token-exchange`; включить "Standard token exchange" (Keycloak 26.2+) на запрашивающем клиенте | нижестоящему нужна своя audience или более узкие scopes |
| Client credentials | собственный токен сервиса | нижестоящий не должен действовать от имени пользователя |

### Admin client
Для `keycloak-admin-client` (создание пользователей, назначение ролей, сессии) заводится отдельный service-account клиент только с теми ролями `realm-management`, которые он использует, и никогда не master admin. Настройка, операции и подводные камни — в [[keycloak-server-administration]].

### Тестирование
Большинству тестов безопасности Keycloak не нужен: `spring-security-test` кладёт поддельный JWT прямо в security context. Настоящий Keycloak в контейнере нужен только для сквозных проверок конфигурации realm, содержимого токенов и сценариев входа. Подробнее о контейнерах — в [[testcontainers]].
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
                .authorities(keycloakConverter)))      // запускает твой настоящий маппинг ролей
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
- `.authorities(converter)` проверяет твой маппинг claims Keycloak; `.authorities(GrantedAuthority...)` обходит его. Используй первый вариант хотя бы раз на каждый конвертер. `@WebMvcTest` не нужен `JwtDecoder`, потому что токен никогда не декодируется.
- Другие помощники: `oauth2Login()` / `oidcLogin()` для приложений со входом, `opaqueToken()` для introspection, `mockJwt()` / `mockOidcLogin()` с `WebTestClient`, `@WithMockUser(roles = "admin")` для unit-тестов method security.
- Настоящий Keycloak: `com.github.dasniko:testcontainers-keycloak` — `new KeycloakContainer("quay.io/keycloak/keycloak:26.8").withRealmImportFile("/test-realm.json")`, а в `@DynamicPropertySource` задай `spring.security.oauth2.resourceserver.jwt.issuer-uri` = `keycloak.getAuthServerUrl() + "/realms/test"`.
- Чтобы получить настоящий токен в таком тесте, включи "Direct access grants" (password grant) только на **тестовом** клиенте. Экспортируй realm через Realm settings → Action → Partial export в `src/test/resources`.

### Свойства Spring Boot
| Свойство | Назначение |
|---|---|
| `spring.security.oauth2.resourceserver.jwt.issuer-uri` | URL realm; discovery и проверка `iss` |
| `...resourceserver.jwt.jwk-set-uri` | URL JWKS; старт без обращения к Keycloak |
| `...resourceserver.jwt.audiences` | обязательные значения `aud` |
| `...resourceserver.jwt.jws-algorithms` | допустимые алгоритмы (по умолчанию `RS256`) |
| `...resourceserver.jwt.authorities-claim-name` / `authority-prefix` | маппинг ролей из плоского claim; для `realm_access.roles` недостаточно |
| `...resourceserver.jwt.principal-claim-name` | claim имени принципала |
| `...resourceserver.opaquetoken.introspection-uri` / `client-id` / `client-secret` | режим opaque-токенов |
| `spring.security.oauth2.client.provider.<id>.issuer-uri` | discovery провайдера |
| `...client.provider.<id>.user-name-attribute` | имя принципала для `OidcUser` |
| `...client.registration.<id>.client-id` / `client-secret` | учётные данные клиента |
| `...client.registration.<id>.authorization-grant-type` | `authorization_code`, `client_credentials`, `refresh_token`, token exchange |
| `...client.registration.<id>.scope` | запрашиваемые scopes (`openid` для входа через OIDC) |
| `...client.registration.<id>.redirect-uri` | переопределить redirect по умолчанию |
| `...client.registration.<id>.client-authentication-method` | `client_secret_basic` (по умолчанию), `client_secret_post`, `private_key_jwt` |

### Чек-лист для продакшена
- Keycloak на HTTPS с фиксированным hostname (`KC_HOSTNAME`), запущен через `start`, а не `start-dev`; последний патч 26.x; подписка на security advisories.
- API проверяют `aud` (Audience mapper + свойство `audiences` или валидатор).
- Client secrets из vault или окружения, никогда не в Git; рассмотри `private_key_jwt`.
- Точные redirect URIs и Web origins, без wildcard. Direct access grants и implicit flow выключены. PKCE `S256` обязателен на клиентах для браузера.
- Access token ≤ 5 минут, ротация refresh token включена.
- У service account для admin client только те роли `realm-management`, которые он использует.
- Для приложений со входом настроены RP-initiated и back-channel logout. На realm включены защита от brute-force и парольная политика.
- Health endpoints в `permitAll`, всё остальное по умолчанию требует аутентификации.

### Диагностика проблем
| Симптом | Вероятная причина | Решение |
|---|---|---|
| 401, `The iss claim is not valid` | токен выпущен через другой URL (`localhost` против `keycloak:8080`, http против https за прокси) | настроить hostname Keycloak так, чтобы все клиенты видели один issuer; этот же URL — в `issuer-uri` |
| 401, `The aud claim is not valid` | нет Audience mapper | добавить его для клиента API |
| 403, хотя у пользователя есть роль | роли не замаплены или не совпадает префикс `ROLE_` | добавить конвертер; проверить `hasRole` против `hasAuthority` |
| приложение не стартует: issuer недоступен | discovery выполняется сразу | задать `jwk-set-uri` или сначала запустить Keycloak |
| `redirect_uri` invalid при входе | URI не зарегистрирован или прокси переписывает схему/хост | зарегистрировать точный URI; за прокси `server.forward-headers-strategy=framework` |
| logout возвращает в приложение, но пользователь всё ещё вошёл | только локальный logout | `OidcClientInitiatedLogoutSuccessHandler` |
| в токене нет `realm_access` | scope `roles` не назначен или mapper не добавляет в access token | проверить назначенные клиенту client scopes |
| цикл входа в BFF | теряется сессионная cookie (SameSite, несколько инстансов без общей сессии) | Spring Session; проверить настройки cookie |
| не находится `KeycloakWebSecurityConfigurerAdapter` | адаптеры удалены | перейти на Spring Security OAuth2 |

- Чтобы посмотреть токен при отладке, используй локальный JWT-декодер или endpoint UserInfo / introspection realm. Никогда не вставляй продакшен-токены на публичные сайты.

## Пример
Полный stateless resource server: зависимости `spring-boot-starter-security` и `spring-boot-starter-oauth2-resource-server`, YAML выше, `SecurityConfig` и конвертер выше и контроллер, который читает вызывающего:
```java
@RestController
class MeController {

    @GetMapping("/me")
    Map<String, Object> me(@AuthenticationPrincipal Jwt jwt, Authentication auth) {
        return Map.of(
                "id", jwt.getSubject(),                                   // стабильный UUID
                "username", jwt.getClaimAsString("preferred_username"),
                "email", Objects.toString(jwt.getClaimAsString("email"), ""),
                "authorities", auth.getAuthorities().stream()
                        .map(GrantedAuthority::getAuthority).sorted().toList());
    }
}
```
Вызов с токеном входа для `alice`, у которой realm role `user`, вернёт примерно `["ROLE_default-roles-demo", "ROLE_offline_access", "ROLE_uma_authorization", "ROLE_user", "SCOPE_email", "SCOPE_openid", "SCOPE_profile"]`: Keycloak также кладёт в `realm_access.roles` роли realm по умолчанию.

## Подводные камни
- Копирование старых туториалов с адаптерами: свойств `keycloak.*` и `KeycloakWebSecurityConfigurerAdapter` больше нет.
- `issuer-uri`, отличающийся от `iss` токена схемой, хостом или портом (имя сервиса в Docker против `localhost`, TLS терминируется на прокси): каждый запрос получает 401.
- Нет проверки `aud`: API принимает любой токен realm, выданный любому клиенту. Собственный `JwtDecoder` молча отключает свойство `audiences`.
- Забытый конвертер ролей (403 при правильной роли) или смешение `hasRole('admin')` с `hasAuthority('admin')`.
- Logout, который очищает только локальную сессию; и ожидание, что logout отзовёт access token — JWT, проверяемые офлайн, действуют до `exp`, поэтому делай их короткими или используй introspection там, где отзыв должен быть мгновенным.
- Связанное: [[jwt-authentication]], [[spring-security-basics]], [[keycloak-server-administration]], [[oauth2-oidc-primer]], [[testcontainers]].
