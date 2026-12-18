---
title: Администрирование Keycloak для Java-разработчика
tags: [keycloak, oauth2, oidc, spring-security, iam]
learned: 2026-12-17
---
## Кратко
Keycloak — сервер управления идентификацией и доступом (IAM): он выполняет вход пользователей (пароли, OTP, passkeys, внешние IdP, LDAP) и выпускает токены OIDC/SAML для зарегистрированных **клиентов**. Всё, что администратор настраивает в **realm** (роли, группы, client scopes, mappers, flows, таймауты), попадает либо в claims токенов, которые читает твой Java-код, либо в параметры запросов, которые отправляет приложение, либо в вызовы, которые код делает через `keycloak-admin-client`. Здесь Server Administration guide прочитан именно с этой стороны, для Keycloak **26.8.x** (последний патч 26.8.3, декабрь 2026); установка и эксплуатация сервера не рассматриваются. Протокольная база (grant'ы, PKCE, токены, scopes, logout) — в [[oauth2-oidc-primer]]; вся сторона Spring (resource server, конвертер ролей, вход, вызовы сервисов, тесты) — в [[spring-security-keycloak]]; основы Spring — в [[jwt-authentication]] и [[spring-security-basics]].

## Основное

### Основные понятия
| Понятие | Что это |
|---|---|
| **Realm** | изолированный тенант: свои пользователи, клиенты, роли, ключи, настройки входа. `master` — только для администрирования самого Keycloak |
| **Client** | приложение или сервис, который просит Keycloak аутентифицировать пользователей или выпустить токены (OIDC или SAML) |
| **User** | учётная запись в realm с учётными данными, атрибутами и членством в ролях/группах |
| **Role** | именованное разрешение. Роли realm глобальны для realm; роли клиента принадлежат одному клиенту; составные (composite) роли содержат другие роли |
| **Group** | дерево пользователей с общими ролями и атрибутами |
| **Client scope** | переиспользуемый набор protocol mappers и привязок ролей, подключаемый к клиентам как default или optional |
| **Protocol mapper** | кладёт данные (claims, роли, атрибуты) в токены или SAML assertions |
| **Identity provider** | внешний источник входа (Google, другой OIDC/SAML IdP), через который Keycloak выступает брокером |
| **User federation** | читает пользователей из внешнего хранилища, например LDAP или Active Directory |
| **Authentication flow** | упорядоченные шаги входа (пароль, OTP, passkey, условия) |
| **Session** | SSO-сессия пользователя и клиентские сессии под ней |
| **Organization** | пользователи бизнес-партнёра или клиента со своими доменами и IdP (B2B / мультитенантность внутри одного realm) |

#### Зрелость функций в 26.8
| Статус | Функции |
|---|---|
| Теперь поддерживается | SCIM API, ротация секрета клиента (два активных секрета), multi-cluster v2 / `stateless` |
| Preview | OID4VCI, параметризованные scopes, делегирование в token exchange, Client Admin API v2 |
| Experimental | верификатор OID4VP, формат mdoc, HTTP-клиент на Vert.x (`http-client:v2`), Helm chart для Operator |
| Deprecated | `multi-site` (используй `stateless`), `clusterless`, неудачные входы в памяти, volatile-сессии, переключатель «Full scope allowed», устаревшие переключатели совместимости OIDC |
| Удалено | Keycloak Realm Operator |

- Preview- или experimental-функции включаются через `--features=<name>` (или `--features=preview` для всех preview); выключаются через `--features-disabled=<name>`.

### Realm'ы, пользователи, группы, роли и организации
Создавай один realm на изолированную базу пользователей, а `master` оставь только администраторам. Внутри realm роли выражают разрешения, группы назначают их массово, а организации моделируют B2B-тенантов.

#### Настройки realm (вкладки админ-консоли)
| Вкладка | Ключевые настройки |
|---|---|
| General | отображаемое имя, frontend URL, политика неуправляемых атрибутов |
| Login | регистрация, «забыли пароль», «запомнить меня», email как username, вход по email, подтверждение email |
| Email | SMTP-хост, порт, адрес отправителя, TLS/auth; нужно для подтверждения email и сброса пароля |
| Themes | темы входа, аккаунта, админки и писем |
| Keys | активные ключи подписи (по умолчанию RS256), ротация ключей через провайдеров с приоритетом |
| Events | запись событий входа и админских событий, слушатели, срок хранения |
| Localization | поддерживаемые локали, переопределение сообщений |
| Security defenses | заголовки (CSP, X-Frame-Options), обнаружение перебора паролей (brute force) |
| Sessions / Tokens | таймауты и время жизни (см. «Токены и сессии») |
| User profile | декларативная схема атрибутов |

#### Пользователи и user profile
- **User profile** — декларативная схема атрибутов пользователя: для каждого атрибута задаются валидаторы (длина, шаблон, email), кто может его видеть или менять (пользователь, админ), обязательность и аннотации для UI входа и аккаунта.
- Атрибуты вне схемы — «неуправляемые» (unmanaged) и по умолчанию выключены; включай их в realm, только если нужны произвольные атрибуты.
- Операции с пользователями: создать, задать учётные данные (временный пароль требует смены при входе), назначить роли и группы, посмотреть сессии, имперсонация (нужна роль `impersonation`; с 26.8 токены имперсонации всегда содержат claim `act`), отправить обязательные действия по email.

#### Роли
| Вид | Где в токенах | Для чего |
|---|---|---|
| Роль realm | `realm_access.roles` | разрешения для многих приложений (`admin`, `user`) |
| Роль клиента | `resource_access.<clientId>.roles` | разрешения конкретного приложения или API |
| Составная роль | раскрывается в свои роли | наборы (`manager` включает `user`) |
| Роли по умолчанию | составная `default-roles-<realm>`, выдаётся каждому новому пользователю | базовый доступ |

#### Группы
- Группы образуют дерево; участники наследуют привязки ролей и атрибуты группы, дочерние группы наследуют от родительских.
- В группы по умолчанию новые пользователи попадают автоматически. Лучше назначать роли группам, а не отдельным пользователям.

#### Организации
Поддерживаются с Keycloak 26; один realm обслуживает много компаний-клиентов.
- У каждой организации есть участники, подтверждённые **домены**, атрибуты и привязанные **identity providers**.
- Identity-first login может направлять пользователей к IdP их организации по домену email. В 26.8 маршрутизация по домену переехала с IdP на сущность домена, и один IdP может быть привязан к нескольким организациям.
- Добавь client scope `organization`, чтобы членство попадало в токены (claim `organization`).
- Членство бывает managed (создаётся через IdP) или unmanaged (приглашение или добавление админом); в 26.8 новые привязки по умолчанию unmanaged.
- Группы организаций (26.6+) дают отдельные деревья групп для каждой организации.

#### Детальные права администрирования (FGAP v2)
- Делегируй права администрирования без полного админа realm, например разреши группе поддержки управлять пользователями только одной группы. Включи «Admin permissions» в настройках realm, затем задай разрешения на пользователей, группы, клиентов и роли в разделе Permissions.

#### Для Java-разработчика
| Понятие админки | В Java-коде |
|---|---|
| Realm | издатель токена `https://<host>/realms/<realm>`; один `issuer-uri` на realm. Несколько realm → `JwtIssuerAuthenticationManagerResolver.fromTrustedIssuers(...)` |
| Id пользователя | claim `sub` (UUID). Используй его как внешний ключ в своей БД, никогда `preferred_username` или email, которые могут меняться |
| Атрибут user profile | невидим приложениям, пока mapper **User Attribute** не положит его в токен: `jwt.getClaimAsString("department")` |
| Роль realm | `realm_access.roles`, вложенный claim: нужен свой `Converter<Jwt, Collection<GrantedAuthority>>` |
| Роль клиента | `resource_access.<clientId>.roles`; читай только запись своего API |
| Группа | по умолчанию в токенах нет. Добавь mapper **Group Membership** (claim `groups`, «Full group path» вкл. или выкл.) |
| Организация | claim `organization`, если запрошен scope `organization`; используй его для разграничения тенантов в запросах |

Чтение своего claim в контроллере:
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
Управление теми же объектами через `keycloak-admin-client` (настройка — в «Автоматизация администрирования из Java»):
```java
RealmResource realm = keycloak.realm("demo");

// пользователь с атрибутом профиля, затем вступление в группу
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

// роль realm
RoleRepresentation admin = realm.roles().get("admin").toRepresentation();
realm.users().get(userId).roles().realmLevel().add(List.of(admin));
```
- Атрибут должен существовать в user profile (или должны быть включены неуправляемые атрибуты), иначе Keycloak отклонит или отбросит его.

### Клиенты, client scopes и protocol mappers
Клиент — это регистрация одного приложения. Его тип, включённые потоки и redirect URI определяют, какие токены он может получить; его client scopes и mappers — что внутри этих токенов.

#### Настройки OIDC-клиента
| Настройка | Смысл |
|---|---|
| Client authentication | вкл. = конфиденциальный (есть секрет или ключ); выкл. = публичный (SPA, мобильное приложение, CLI) |
| Standard flow | authorization code (+ PKCE), основной вариант для приложений с пользователями |
| Direct access grants | resource-owner password grant; держи выключенным, кроме тестов |
| Implicit flow | устаревший; держи выключенным |
| Service accounts roles | grant client credentials; клиент получает пользователя service account |
| Standard token exchange | разрешает клиенту обмен токенов (RFC 8693) |
| OAuth 2.0 Device Authorization Grant | для телевизоров и CLI |
| OIDC CIBA Grant | раздельная (backchannel) аутентификация |
| Valid redirect URIs | точные URL (wildcard только в dev) |
| Valid post logout redirect URIs | разрешённые адреса после logout (`+` = как redirect URI) |
| Web origins | CORS origins (`+` = из redirect URI) |
| Front/back-channel logout URL | куда Keycloak отправляет уведомления о logout |

- Методы аутентификации клиента: секрет клиента (ротация в 26.8, до двух активных секретов), подписанный JWT с секретом клиента, подписанный JWT с закрытым ключом (`private_key_jwt`), X.509 (mTLS, [[mtls-and-service-to-service-auth]]).
- Расширенные настройки: метод PKCE (`S256`), переопределение времени жизни access-токена, привязка DPoP, обязательный PAR.

#### Client scopes
- Client scope объединяет protocol mappers и привязки ролей. Подключается к клиенту как **Default** (применяется всегда) или **Optional** (только когда клиент запросил его через `scope=`).
- Встроенные scopes: `openid`, `profile`, `email`, `address`, `phone`, `roles`, `web-origins`, `microprofile-jwt`, `offline_access`, `acr`, `basic` (добавляет `sub`, `auth_time`), `organization`. «Default client scopes» на уровне realm добавляются каждому новому клиенту.
- Вкладка клиента **Client scopes → Evaluate** показывает точный access-токен, ID token и UserInfo для любого пользователя: самый быстрый способ отладить claims.

#### Частые protocol mappers
| Mapper | Добавляет |
|---|---|
| User Attribute | атрибут пользователя как claim |
| User Property | встроенное свойство (username, email) |
| Hardcoded claim | фиксированное значение |
| Group Membership | пути групп, например `groups` |
| User Realm Role / User Client Role | роли под выбранным именем claim |
| Audience | дополнительное значение `aud` |
| Audience Resolve | audience клиентов, чьи роли есть в токене |
| Allowed Web Origins | claim `allowed-origins` для CORS |
| Organization Membership | claim `organization` |

- У каждого mapper есть переключатели для ID token, access-токена, облегчённого access-токена, UserInfo и token introspection. «Always use lightweight access token» на клиенте делает access-токены маленькими; resource server'ы получают подробности через introspection.

#### Эндпоинты OIDC
База: `https://<host>/realms/<realm>`.

| Эндпоинт | Путь |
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

#### SAML-клиенты и политики клиентов
- SAML: client ID — это entity ID сервис-провайдера (SP). Ключевые настройки: URL assertion consumer service, формат name ID, подпись и шифрование документов и assertions, front/back-channel logout. Метаданные IdP: `/realms/<realm>/protocol/saml/descriptor`. Mappers работают как в OIDC, но создают атрибуты SAML.
- Политики клиентов (client policies) применяют исполнителей (обязательный PKCE, обязательный PAR, запрет implicit flow, ограничение protocol mappers исполнителем `allowed-protocol-mappers` из 26.8) к клиентам, подходящим под условия. Используй их или встроенные профили FAPI, чтобы навязать правила всем клиентам сразу, а не проверять каждого.

#### Для Java-разработчика
| Твоё приложение | Настройки клиента | Сторона Spring |
|---|---|---|
| Только REST API | клиент не нужен; создай его, только чтобы владеть ролями клиента или быть audience | `spring-boot-starter-oauth2-resource-server`, `issuer-uri` |
| Серверное приложение / BFF | конфиденциальный, Standard flow, redirect `{baseUrl}/login/oauth2/code/<registrationId>` | `oauth2-client`, `authorization-grant-type: authorization_code` |
| Пакетная задача / сервис-вызыватель | конфиденциальный, только Service accounts roles | `oauth2-client`, `authorization-grant-type: client_credentials` |
| CLI-утилита | публичный, Device grant | опрашивать device endpoint или использовать device-code grant в HTTP-клиенте |

- `scope:` в регистрации Spring запрашивает **optional** client scopes; default scopes приходят и так.
- `aud` содержит `account`, пока не добавлен mapper **Audience**; свойству `audiences` в Spring он нужен.
- Используй **Client scopes → Evaluate**, чтобы увидеть точный токен пользователя, прежде чем писать конвертер.
- При ротации секрета клиента (26.8) старый и новый секреты работают в течение льготного периода; обнови секрет в приложении до истечения старого.
- Облегчённые access-токены теряют большинство claims: Java resource server'ам тогда нужна introspection непрозрачных токенов, чтобы их прочитать.

Создание конфиденциального клиента с audience mapper из Java:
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
    id = CreatedResponseUtil.getCreatedId(r);   // внутренний UUID, а не clientId
}
String secret = realm.clients().get(id).getSecret().getValue();
```
- В SAML Java-приложения обычно используют `saml2Login()` из Spring Security: зарегистрируй метаданные SP приложения как SAML-клиент и укажи Spring дескриптор IdP realm'а.

### Аутентификация
Поведение входа задают **authentication flows**: деревья исполнений (шагов) и подпотоков, каждый помечен как Required, Alternative, Conditional или Disabled. Скопируй встроенный flow, измени копию, затем привяжи её к realm или переопредели для отдельного клиента.

#### Встроенные flows
| Flow | Для чего |
|---|---|
| `browser` | интерактивный вход (cookie, перенаправление на IdP, форма логина/пароля, OTP) |
| `direct grant` | password grant на token endpoint |
| `registration` | форма саморегистрации |
| `reset credentials` | «забыли пароль» |
| `clients` | как аутентифицируются конфиденциальные клиенты |
| `first broker login` | первый вход через внешний IdP (создать или связать аккаунт) |
| `docker auth` | протокол Docker registry |

#### Требования к исполнениям
| Требование | Эффект |
|---|---|
| Required | должно пройти успешно |
| Alternative | должна пройти одна из альтернатив того же уровня |
| Conditional | подпоток выполняется, только если его условия истинны |
| Disabled | пропускается |

- Полезные условия: *Condition – user configured* (у пользователя есть этот credential), *user role*, *level of authentication* (step-up), *client scope*, *user attribute*.

#### MFA и вход без пароля
- **OTP:** TOTP/HOTP через приложения-аутентификаторы; политика (алгоритм, число цифр, период) — Authentication → Policies → OTP Policy. Стандартный browser flow уже спрашивает OTP, если он настроен у пользователя.
- **WebAuthn / passkeys:** ключи безопасности и платформенные аутентификаторы, как второй фактор (*WebAuthn Authenticator*) или без пароля (*WebAuthn Passwordless Authenticator*). Passkeys можно предложить прямо на форме ввода имени пользователя.
- **Коды восстановления:** резервные коды как дополнительный вариант второго фактора.
- **Step-up:** сопоставь значения `acr` уровням (Realm settings → General → ACR to LoA mapping); клиенты запрашивают `acr_values` или параметр `claims`, и Keycloak запускает соответствующий условный подпоток.

#### Обязательные действия (required actions)
- Действия, которые пользователь должен выполнить при следующем входе: Configure OTP, Update Password, Verify Email, Update Profile, Update Email, Terms and Conditions, Webauthn Register (и вариант Passwordless), Delete Account, Delete Credential.
- «Default action» применяет действие к каждому новому пользователю. Приложения запускают их по запросу через `kc_action=<name>` в запросе на вход (application-initiated actions).

#### Политика паролей
Authentication → Policies → Password policy.

| Политика | Пример |
|---|---|
| Минимальная / максимальная длина | 12 / 64 |
| Цифры, заглавные, строчные, спецсимволы | по 1 |
| Not username / Not email | вкл. |
| История паролей | последние 5 нельзя повторять |
| Срок действия пароля | 365 дней |
| Чёрный список паролей | файл запрещённых паролей |
| Регулярное выражение | свой шаблон |
| Алгоритм хеширования / итерации | по умолчанию Argon2 (PBKDF2 в режиме FIPS) |

#### Защита от перебора и события
- Realm settings → Security defenses → Brute force detection. Режимы: блокировка навсегда, временно, или сначала временно, потом навсегда. Настраиваются максимум неудачных входов, шаг ожидания, максимальное ожидание, время сброса счётчика. С 26.8 данные о неудачных входах по умолчанию хранятся в базе данных, поэтому блокировки переживают перезапуски и работают во всём кластере.
- События: включи события пользователей (LOGIN, LOGIN_ERROR, REGISTER, LOGOUT, CODE_TO_TOKEN, …) и админские события в Realm settings → Events, со сроком хранения. Отправляй их дальше через SPI слушателя событий или читай через Admin REST API.

#### Для Java-разработчика
Аутентификация полностью происходит на страницах Keycloak; приложение влияет на неё только параметрами запроса на авторизацию и читает результат из claims токена.

| Что нужно | Что отправить в запросе на вход | Что проверить в токене |
|---|---|---|
| Step-up (MFA для чувствительной страницы) | `acr_values=<level>` (или `claims`) | claim `acr` равен уровню |
| Принудительный повторный вход | `prompt=login` или `max_age=<seconds>` | `auth_time` свежий |
| Пропустить страницу входа и использовать один IdP | `kc_idp_hint=<alias>` | claim `identity_provider`, если есть mapper |
| Дать пользователю настроить OTP / passkey / сменить пароль | `kc_action=CONFIGURE_TOTP` (или `UPDATE_PASSWORD`, `webauthn-register`, …) | — |
| Подставить имя пользователя | `login_hint=<username>` | — |

Параметры в Spring добавляются через кастомайзер запроса на авторизацию:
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
Проверяй уровень на стороне API, потому что клиент может не отправить `acr_values`:
```java
@PreAuthorize("authentication.token.claims['acr'] == 'gold'")
public void transferMoney(Transfer t) { ... }
```
- Значение `acr` — то имя уровня, которое задано в *ACR to LoA mapping*. Политика паролей, защита от перебора и настройки OTP не требуют Java-кода; обрабатывай только итоговые ошибки (например, `401`, когда пользователь отменил вход). Для аудита входов из Java читай сохранённые события admin-клиентом: `realm.getEvents()` и `realm.getAdminEvents()`.

### Токены и сессии
SSO-сессия начинается при входе и содержит по одной клиентской сессии на приложение; токены выпускаются из неё и умирают вместе с ней. Короткие access-токены плюс refresh-токены — норма; таймауты сессий задают, сколько пользователь остаётся вошедшим.

#### Типы токенов
| Токен | Назначение | Время жизни задаёт |
|---|---|---|
| ID token | кто пользователь (для клиента) | время жизни access-токена |
| Access-токен | bearer-учётные данные для API | время жизни access-токена |
| Refresh-токен | получить новые токены без входа | SSO session idle / max |
| Offline-токен | refresh-токен, который переживает logout, для долгих задач (scope `offline_access`) | offline session idle / max |

- Все токены — JWT, подписанные активным ключом realm (по умолчанию RS256; также доступны ES256, PS256, EdDSA и HMAC).

#### Таймауты по умолчанию (Realm settings → Sessions / Tokens)
| Настройка | По умолчанию |
|---|---|
| Access token lifespan | 5 мин |
| Access token lifespan for implicit flow | 15 мин |
| SSO session idle | 30 мин |
| SSO session max | 10 ч |
| Remember-me idle / max | 0 = как значения SSO |
| Offline session idle | 30 дней |
| Offline session max limited | выкл. |
| Client login timeout (время жизни code) | 1 мин |
| Login timeout | 30 мин |
| Login action timeout | 5 мин |
| User-initiated action lifespan (ссылки в письмах) | 5 мин |
| Admin-initiated action lifespan | 12 ч |

- Большинство из них можно переопределить для клиента в Advanced → Advanced settings.

#### Refresh-токены, сессии, logout
- **Revoke refresh token** (по умолчанию выкл.): каждый refresh-токен можно использовать один раз (или N раз через *Refresh token max reuse*). Включи для ротации.
- Refresh-токен истекает в более раннее из SSO session idle и SSO session max. Явно отзывай токены через revocation endpoint, вкладку Sessions пользователя или *Sign out all active sessions*.
- Сессии пользователей хранятся в базе данных (persistent sessions, по умолчанию с 26) и кешируются в памяти, поэтому перезапуски и rolling upgrade не разлогинивают пользователей. Volatile-сессии (только в памяти) в 26.8 устарели. Админы смотрят и завершают сессии по пользователю, по клиенту или во всём realm.
- При включённом «Always use lightweight access token» у клиента access-токены несут только необходимые claims; mappers, отмеченные для introspection, всё равно попадают в ответ introspection. Используй это, когда токены становятся слишком большими для заголовков.

| Механизм logout | Как |
|---|---|
| RP-initiated | приложение перенаправляет браузер на end-session endpoint с `id_token_hint` и `post_logout_redirect_uri` |
| Front-channel | Keycloak загружает front-channel logout URL каждого клиента в скрытых iframe |
| Back-channel | Keycloak отправляет POST с подписанным logout token на back-channel URL каждого клиента (нужен сетевой доступ к приложению) |
| Админ | завершить сессии в консоли или через Admin REST API |
| Not-before revocation | сделать недействительными все токены, выпущенные до момента времени (realm или клиент), с возможной рассылкой клиентам |

#### Для Java-разработчика
| Настройка Keycloak | Влияние на Java-приложение |
|---|---|
| Access token lifespan | сколько отозванный или пониженный в правах пользователь может продолжать вызывать API с JWT. Spring проверяет JWT офлайн, поэтому отзыв не виден до истечения |
| SSO session idle / max | когда OAuth2-клиент Spring не сможет обновить токен и пользователю придётся войти снова. Таймаут HTTP-сессии держи не дольше SSO session max |
| Revoke refresh token | каждое обновление возвращает новый refresh-токен; `OAuth2AuthorizedClientManager` в Spring сохраняет его автоматически. Не обновляй одним и тем же токеном из двух потоков |
| Offline-сессии | запрашивай scope `offline_access` для задач, которые должны работать после logout; храни offline-токен зашифрованным |
| Ключи realm / ротация | `NimbusJwtDecoder` в Spring заново загружает JWKS, когда видит незнакомый `kid`; держи старые ключи пассивными, пока не истекут старые токены |
| Back-channel logout URL | направь его на `/logout/connect/back-channel/<registrationId>` в Spring (включается через `oidcLogout().backChannel()`) |
| Облегчённый access-токен | claims уходят в introspection; используй `opaqueToken()` в resource server |

- Сдвиг часов: Spring по умолчанию принимает токены до 60 секунд после `exp` (`JwtTimestampValidator`). Синхронизируй часы серверов, а не увеличивай это значение.
- Если отзыв должен быть мгновенным (уволенный сотрудник, украденный токен), держи access-токены на 1–5 минутах или используй introspection непрозрачных токенов для этих эндпоинтов ценой одного вызова Keycloak на запрос.

Операции с сессиями из Java:
```java
UserResource user = realm.users().get(userId);
List<UserSessionRepresentation> sessions = user.getUserSessions();
user.logout();                         // завершает все сессии пользователя, запускает back-channel logout
realm.deleteSession(sessionId, false); // завершить одну сессию
```
- Завершение сессий останавливает обновление, но уже выданные access-токены остаются действительными до истечения.

### Брокеринг идентификации и федерация пользователей
Брокеринг позволяет пользователям входить через внешний identity provider, а токены всё равно выпускает Keycloak. Федерация делает существующий каталог пользователей (LDAP, Active Directory) источником пользователей и паролей.

#### Identity providers (брокеринг)
| Тип | Примеры |
|---|---|
| Социальные | Google, GitHub, Microsoft, Apple, Facebook, GitLab, LinkedIn, … |
| OpenID Connect v1.0 | Azure AD / Entra ID, Okta, другой Keycloak |
| SAML v2.0 | ADFS, корпоративные IdP |
| Keycloak OpenID Connect | другой realm Keycloak с настройками по умолчанию для Keycloak |

- Добавляется в Identity providers; Keycloak показывает свой redirect URI (`/realms/<realm>/broker/<alias>/endpoint`), который нужно зарегистрировать во внешнем IdP. Для OIDC IdP настройки импортируются из их discovery URL.

| Настройка | Назначение |
|---|---|
| Alias | используется в URL и в `kc_idp_hint=<alias>`, чтобы пропустить страницу входа |
| Sync mode | `import` (только при первом входе), `force` (обновлять при каждом входе), `legacy` |
| Trust email | считать email от IdP подтверждённым |
| First login flow | по умолчанию `first broker login`: проверка профиля, затем создание или связывание аккаунта |
| Post login flow | дополнительные шаги после каждого входа через IdP (например, OTP) |
| Hide on login page | использовать только через `kc_idp_hint` или организации |
| Store tokens | хранить токены IdP, чтобы приложение могло получить их позже |

- **Mappers** на IdP копируют claims или атрибуты в атрибуты пользователя, назначают роли или группы по claims IdP или задают имя пользователя. С организациями IdP привязывается к одной или нескольким организациям и выбирается по домену email.
- **Связывание аккаунтов:** если вход через IdP совпадает с существующим аккаунтом по email, first broker login flow просит пользователя подтвердить повторной аутентификацией (или ссылкой в письме) перед связыванием. Не сочетай «trust email» с автоматическим связыванием для IdP, которые не подтверждают email, иначе аккаунты можно захватить.

#### Федерация LDAP / Active Directory
User federation → Add LDAP provider.

| Настройка | Заметки |
|---|---|
| Vendor | Active Directory, Red Hat Directory Server, другое |
| Connection URL / bind DN / credential | используй `ldaps://` или StartTLS |
| Users DN, атрибуты LDAP для username / RDN / UUID | где и как искать пользователей (`sAMAccountName`, `objectGUID` для AD) |
| Edit mode | `READ_ONLY`, `WRITABLE` (изменения записываются обратно), `UNSYNCED` (изменения остаются в Keycloak) |
| Import users | вкл. = копировать пользователей в БД Keycloak; выкл. = каждый раз обращаться к LDAP |
| Sync settings | периодическая полная синхронизация и синхронизация изменённых пользователей |
| Kerberos integration | десктопный SSO через SPNEGO |

- LDAP **mappers** сопоставляют атрибуты (`mail` → `email`), группы (`group-ldap-mapper`), роли (`role-ldap-mapper`) и особенности AD (`msad-user-account-control-mapper` для истечения паролей и отключённых аккаунтов).
- Проверка пароля всегда идёт в LDAP; Keycloak никогда не хранит пароли LDAP. Свои хранилища добавляются через User Storage SPI.
- **Kerberos:** отдельный Kerberos-провайдер или опция Kerberos у LDAP-провайдера включает SPNEGO: браузеры в домене входят без пароля. Нужен keytab для сервисного принципала Keycloak (`HTTP/auth.example.com@REALM`).

#### Для Java-разработчика
Брокеринг и федерация специально невидимы для приложения: оно всегда получает токены, выпущенные Keycloak, с его `iss` и `sub`, независимо от того, вошёл пользователь по паролю, через Google, Entra ID или LDAP. Отдельная регистрация в Spring для каждого внешнего IdP не нужна.
- **Выбор IdP из приложения:** отправь `kc_idp_hint=<alias>`; для организаций identity-first login сам маршрутизирует по домену email.
- **Узнать, как вошёл пользователь:** добавь mapper, который кладёт alias IdP или claim IdP в токен; по умолчанию там ничего нет.
- **Вызов API внешнего провайдера** (например, Microsoft Graph): включи *Store tokens* на IdP, выдай пользователю роль клиента `broker` `read-token`, затем сделай GET `/realms/<realm>/broker/<alias>/token` с access-токеном Keycloak этого пользователя.
- **Пользователи LDAP** сохраняют стабильный `sub` в Keycloak; DN и GUID из LDAP лежат в атрибутах пользователя (`LDAP_ENTRY_DN`, `LDAP_ID`). Выводи их в claims, только если они нужны приложению.
- **Запись в LDAP** из приложения идёт через Keycloak (admin-клиент или account console); при edit mode `READ_ONLY` изменения отклоняются.

```java
UserResource user = realm.users().get(userId);

// какие внешние аккаунты привязаны
List<FederatedIdentityRepresentation> links = user.getFederatedIdentity();

// привязать существующего пользователя Keycloak к аккаунту GitHub
var link = new FederatedIdentityRepresentation();
link.setIdentityProvider("github");
link.setUserId("12345");          // id в GitHub
link.setUserName("alice-gh");
user.addFederatedIdentity("github", link).close();

// LDAP: откуда пришёл пользователь, и запуск синхронизации
String providerId = user.toRepresentation().getFederationLink();
realm.userStorage().syncUsers(providerId, "triggerChangedUsersSync");
```

### Автоматизация администрирования из Java
Всё в админ-консоли — это вызовы Admin REST API под `/admin/realms/{realm}/...`. Java-код обращается к нему через `keycloak-admin-client`; скрипты используют `kcadm.sh`; целые конфигурации realm переносятся JSON-экспортом.

#### Доступ для твоего кода
Создай конфиденциального клиента, у которого включены только Service accounts roles, и выдай его service account нужные роли клиента `realm-management`:

| Роль | Разрешает |
|---|---|
| `view-users`, `query-users` | читать и искать пользователей |
| `manage-users` | создавать, менять, удалять пользователей; сбрасывать пароли; управлять сессиями |
| `view-clients`, `manage-clients` | читать / менять клиентов |
| `view-realm`, `manage-realm` | читать / менять настройки realm, роли, экспорт |
| `view-events`, `manage-events` | читать события / менять настройки событий |
| `realm-admin` | всё в realm; избегай для приложений |

- Для более узких прав (только пользователи одной группы) используй детальные права администрирования.

#### keycloak-admin-client
- Выпускается из отдельного проекта `keycloak-client` и поддерживает несколько последних версий сервера, поэтому его версия не обязана точно совпадать с сервером.
```java
Keycloak keycloak = KeycloakBuilder.builder()
        .serverUrl("https://auth.example.com")
        .realm("demo")                                   // realm сервисного клиента
        .grantType(OAuth2Constants.CLIENT_CREDENTIALS)
        .clientId("user-admin")
        .clientSecret(System.getenv("KC_ADMIN_SECRET"))
        .build();

RealmResource realm = keycloak.realm("demo");
```
- Объектная модель повторяет дерево URL: `realm.users()`, `realm.clients()`, `realm.roles()`, `realm.groups()`, `realm.identityProviders()`, `realm.organizations()`, `realm.clientScopes()`, `realm.flows()`. Каждый возвращает прокси ресурса JAX-RS; `toRepresentation()` читает, `update(rep)` записывает.
- `create(...)` возвращает `Response`: закрой его, проверь `201` и получи новый id через `CreatedResponseUtil.getCreatedId`. Ошибки бросают подклассы `WebApplicationException` (`NotFoundException`, `ClientErrorException` со статусом 409 для дубликатов).
- Как Spring-бин объявляй его с `@Bean(destroyMethod = "close")`, чтобы HTTP-клиент освобождался; настройки подключения — твои собственные свойства (например, `keycloak.admin.*`), библиотека не читает конфигурацию Spring. `serverUrl` — базовый URL без `/realms`.
- Операции уровня клиента принимают внутренний UUID клиента, а не его `clientId`: сначала найди его через `realm.clients().findByClientId("orders-api").getFirst().getId()`, затем `realm.users().get(userId).roles().clientLevel(uuid).add(List.of(role))`.
- Учётные данные с `setTemporary(true)` заставляют сменить пароль при первом входе; `realm.users().get(userId).executeActionsEmail(List.of("VERIFY_EMAIL"))` отправляет письмо с обязательными действиями (нужен настроенный SMTP).
- Клиент работает на RESTEasy; если он конфликтует с Jersey или другим стеком JAX-RS в classpath, исключи конфликтующий провайдер.
- Каждый вызов — это HTTP round trip: кэшируй часто читаемые данные. Прежде чем писать свою синхронизацию пользователей, проверь, не покрывает ли это SCIM API (поддерживается с 26.8).

#### kcadm.sh (Admin CLI)
Полезен в CI и скриптах настройки рядом с Java-проектом:
```bash
kcadm.sh config credentials --server https://auth.example.com --realm master --user admin
kcadm.sh create realms -s realm=demo -s enabled=true
kcadm.sh create users -r demo -s username=alice -s enabled=true
kcadm.sh set-password -r demo --username alice --new-password 's3cret' --temporary
kcadm.sh add-roles -r demo --uusername alice --rolename user
kcadm.sh get clients -r demo -q clientId=orders-api --fields id,clientId
```

#### Экспорт и импорт realm, события
| Способ | Для чего |
|---|---|
| Admin console → Realm settings → Action → Partial export | JSON realm, при желании с группами, ролями и клиентами (секреты скрыты) |
| Partial import (консоль или `realm.partialImport(rep)`) | добавить или перезаписать клиентов, роли, пользователей в существующем realm |
| Импорт при старте (`--import-realm`, Testcontainers `withRealmImportFile`) | воспроизводимые realm для разработки и тестов |

- Держи `realm-export.json` в репозитории для локальной разработки и интеграционных тестов ([[testcontainers]]); убери реальных пользователей и секреты.
```java
List<EventRepresentation> logins = realm.getEvents(
        List.of("LOGIN_ERROR"), null, null, null, null, null, 0, 100);
List<AdminEventRepresentation> changes = realm.getAdminEvents();
```
- Хранение событий нужно включить в Realm settings → Events. Для потоковой отправки событий в Kafka или SIEM Keycloak нужно расширение-слушатель событий (Server Developer guide), а не опрос.

### Authorization Services
Authorization Services выносят решения о доступе из Java-кода в Keycloak: ты описываешь защищённые **ресурсы** и **scopes**, пишешь **политики** (кто) и объединяешь их в **разрешения** (что). Используй их, когда права должны меняться без деплоя или ими управляют не разработчики; иначе роли плюс `@PreAuthorize` проще.

#### Модель
| Элемент | Смысл | Пример |
|---|---|---|
| Resource server | конфиденциальный клиент с включённой *Authorization* | `orders-api` |
| Ресурс | что-то защищённое, с URI, типом и необязательным владельцем | `Order #42`, URI `/orders/*` |
| Scope | действие над ресурсом | `view`, `edit`, `delete` |
| Политика | условие «кто/когда» | роль `manager`, группа `/finance`, время 9–18, клиент, regex по атрибуту, агрегат |
| Разрешение | связь ресурсов/scopes с политиками, по ресурсу или по scope | `edit` на `Order` требует `manager` |
| Стратегия решения | как объединяются несколько политик | Unanimous, Affirmative, Consensus |
| Режим применения политик | значение по умолчанию на стороне realm | Enforcing, Permissive, Disabled |

- Вкладка клиента **Authorization → Evaluate** отвечает на вопрос «может ли пользователь X выполнить scope Y над ресурсом Z?» без всякого кода.
- Java-приложение обменивает access-токен пользователя на **Requesting Party Token (RPT)** на token endpoint с `grant_type=urn:ietf:params:oauth:grant-type:uma-ticket`. RPT несёт выданные разрешения в `authorization.permissions` (id/имя ресурса + scopes). С `response_mode=decision` Keycloak возвращает только разрешено/запрещено.

#### Вариант A: фильтр policy enforcer (Spring Boot)
Зависимость `org.keycloak:keycloak-policy-enforcer` (та же мажорная версия, что у сервера). Добавь его servlet-фильтр после фильтра bearer-токенов Spring:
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
- Фильтр сопоставляет запрос с ресурсом по пути, запрашивает у Keycloak нужные scopes и возвращает 403 при отказе.

#### Вариант B: AuthzClient в коде сервиса
Зависимость `org.keycloak:keycloak-authz-client`. Для проверок внутри бизнес-логики и создания ресурсов на пользователя (например, один ресурс на документ, владелец — его автор):
```java
AuthzClient authz = AuthzClient.create(new Configuration(
        "https://auth.example.com", "demo", "orders-api",
        Map.of("secret", System.getenv("ORDERS_API_SECRET")), null));

// зарегистрировать ресурс, которым владеет пользователь (Protection API)
var res = new ResourceRepresentation("Order " + orderId, Set.of(new ScopeRepresentation("view"), new ScopeRepresentation("edit")),
        "/orders/" + orderId, "urn:orders:order");
res.setOwner(userId);
res.setOwnerManagedAccess(true);           // владелец может делиться им через account console
authz.protection().resource().create(res);

// запросить решение с access-токеном пользователя
var request = new AuthorizationRequest();
request.addPermission("Order " + orderId, "edit");
try {
    authz.authorization(userAccessToken).authorize(request);   // бросает исключение при отказе
} catch (AuthorizationDeniedException e) {
    throw new AccessDeniedException("Not allowed to edit order " + orderId);
}
```
- Цена: каждое решение — это вызов Keycloak (кешируй RPT пользователя на время его жизни), а политики живут вне код-ревью и тестов. Держи определения политик в экспорте realm под контролем версий.

### Настройка админки → где это в Java-коде
Когда что-то в Java-приложении ведёт себя неожиданно, найди здесь настройку админки по симптому.

| Где в админ-консоли | Настройка | Где проявляется в Java / Spring |
|---|---|---|
| Realm settings → General | Frontend URL | `iss` токена; должен совпадать с `issuer-uri` в Spring |
| Realm settings → Keys | активный ключ, алгоритм | `kid` / `alg` в заголовке JWT; `jws-algorithms`, если не RS256 |
| Realm settings → Tokens | access token lifespan | `exp`; сколько живёт отозванный доступ |
| Realm settings → Sessions | SSO session idle / max | когда refresh в `OAuth2AuthorizedClientManager` падает → повторный вход |
| Realm settings → User profile | атрибуты | нужен mapper, чтобы они стали claims |
| Realm settings → Login | email как username | `preferred_username` равен email |
| Realm roles / Client → Roles | имена ролей | `realm_access.roles` / `resource_access.<client>.roles` → твой конвертер authorities |
| Groups | членство | claim `groups` только с mapper Group Membership |
| Clients → Settings | client authentication | публичный или конфиденциальный; `client-secret` в Spring |
| Clients → Settings | valid redirect URIs | ошибки `invalid redirect_uri` в `oauth2Login` |
| Clients → Settings | web origins | ошибки CORS в браузерных приложениях |
| Clients → Credentials | секрет / ротация | `spring.security.oauth2.client.registration.*.client-secret` |
| Clients → Client scopes | default или optional | optional нужно указать в `scope:` регистрации Spring |
| Client scopes → Mappers | Audience mapper | `aud`; `audiences` в Spring |
| Clients → Advanced | облегчённый access-токен | claims только через introspection (`opaqueToken()`) |
| Clients → Advanced | back-channel logout URL | `/logout/connect/back-channel/<id>` в Spring |
| Clients → Service account roles | роли машинного пользователя | authorities вызовов с client credentials |
| Authentication → Flows | step-up подпотоки | claim `acr`; параметр запроса `acr_values` |
| Authentication → Required actions | действия | параметр запроса `kc_action` |
| Identity providers | alias | параметр запроса `kc_idp_hint` |
| Organizations | членство | claim `organization` (со scope `organization`) |
| Realm settings → Events | хранение событий | `realm.getEvents()` в admin-клиенте |
| Client → Authorization | ресурсы, политики | решения policy enforcer / `AuthzClient` |

#### Вопросы к администратору Keycloak
- Имя realm и публичный URL издателя для каждого окружения?
- Id клиентов, и какие из них конфиденциальные?
- Какие claims несут роли, группы и тенанта, и есть ли audience mapper для нашего API?
- Время жизни access-токена и SSO session max?
- Зарегистрирован ли back-channel logout URL для нашего приложения?
- Есть ли клиент с service account и минимальными ролями `realm-management` для нашего кода с admin-клиентом?
- Есть ли очищенный экспорт realm, который можно использовать в тестах?

## Подводные камни
- Использование `master` для приложений: администраторы Keycloak смешиваются с твоими пользователями; держи один realm на базу пользователей.
- Хранение `preferred_username` или email как ключа пользователя: оба могут меняться; используй `sub`.
- Ожидание групп, атрибутов пользователя или имени IdP в токене без mapper: по умолчанию там ничего нет; сначала проверь **Client scopes → Evaluate**.
- Нет Audience mapper для твоего API: в `aud` только `account`, и resource server, проверяющий `audiences`, отклоняет каждый токен.
- «Trust email» + автоматическое связывание для IdP, который не подтверждает email: захват аккаунтов.
- Logout пользователя или завершение его сессий не убивает уже выданные access-токены: держи короткое время жизни или используй introspection для чувствительных эндпоинтов.
- Выдача service account приложения роли `realm-admin`: утёкший секрет тогда владеет всем realm; давай только нужные роли `realm-management`.
- Проверка step-up только на стороне клиента: клиент может пропустить `acr_values`, поэтому API должен проверять claim `acr`.
- Authorization Services добавляют вызов Keycloak на каждое решение и выносят правила из код-ревью; используй их, только когда права должны меняться без деплоя.
- Связанное: [[oauth2-oidc-primer]], [[authentication-vs-authorization]], [[jwt-authentication]], [[api-security-checklist]], [[workload-identity-and-secret-zero]].
