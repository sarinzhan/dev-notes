---
title: Введение в OAuth 2.0 и OpenID Connect
tags: [oauth2, oidc, security, tokens, jwt]
learned: 2026-12-17
---
## Кратко
**OAuth 2.0** (RFC 6749) — про *авторизацию*: приложение получает **access-токен**, чтобы вызывать API от имени пользователя, ни разу не увидев его пароль. **OpenID Connect (OIDC)** — тонкий слой поверх, который добавляет *аутентификацию*: **ID token** сообщает приложению, кто пользователь. ID token — для приложения, в которое вошёл пользователь; access-токен — для API. Вход пользователей идёт через authorization code flow с PKCE, машины используют client credentials, а API проверяет JWT локально по публичным ключам издателя. Это протокольная база для [[keycloak-server-administration]]; общая карта аутентификации и авторизации — в [[authentication-vs-authorization]].

## Основное

### OAuth 2.0 и OpenID Connect
| | OAuth 2.0 | OpenID Connect |
|---|---|---|
| Отвечает на вопрос | «Может ли это приложение вызвать этот API?» | «Кто вошёл?» |
| Главный результат | access-токен | ID token (плюс access-токен) |
| Аудитория токена | API (resource server) | приложение (client) |
| Включается | любым запросом к серверу авторизации | наличием `openid` в запрошенных scopes |
| Дополнительно | scopes, refresh-токены | эндпоинт UserInfo, discovery, стандартные claims, logout |

- Keycloak реализует оба, поэтому на практике каждый вход — это вход по OIDC, который заодно даёт access-токен OAuth. Никогда не отправляй ID token в API как bearer-токен.
- SAML 2.0 — более старая альтернатива OIDC для входа на основе XML; Keycloak её поддерживает, но новым Java-приложениям стоит использовать OIDC.

### Четыре роли
| Роль OAuth | Смысл | В системе Keycloak + Spring |
|---|---|---|
| Владелец ресурса (resource owner) | человек, которому принадлежат данные и который может дать доступ | конечный пользователь |
| Клиент (client) | приложение, которому нужен доступ | Spring-приложение с `oauth2Login()` или `oauth2Client()`; *client* в Keycloak |
| Сервер авторизации (authorization server) | аутентифицирует пользователя и выпускает токены | Keycloak (один realm) |
| Сервер ресурсов (resource server) | API, который принимает access-токены | Spring-приложение с `oauth2ResourceServer()` |

- Одно Java-приложение может играть две роли: BFF — *клиент* для Keycloak и вызывает API; API, который вызывает другой API, — *resource server*, который ещё и выступает *клиентом*.
- **Front channel:** сообщения через браузер пользователя с помощью редиректов (видны браузеру, их можно подменить). **Back channel:** прямые HTTPS-вызовы сервер-сервер (например, приложение вызывает token endpoint). Секреты и токены передаются здесь.

### Authorization code flow с PKCE
Этот поток стоит за каждым входом пользователя через `oauth2Login()` в Spring и Keycloak. Браузер несёт только одноразовый code; токены передаются от сервера к серверу.
1. Пользователь открывает приложение и нажимает «Войти».
2. Приложение создаёт `state`, `nonce` и `code_verifier` и перенаправляет браузер на authorization endpoint с `client_id`, `redirect_uri`, `scope=openid …`, `state`, `nonce` и `code_challenge` (хеш S256 от verifier).
3. Пользователь входит на странице Keycloak (пароль, OTP, passkey, внешний IdP).
4. Keycloak перенаправляет браузер обратно на `redirect_uri` с короткоживущим `code` и тем же `state`.
5. Приложение проверяет, что `state` совпадает с отправленным.
6. По back channel приложение отправляет POST с `code`, `code_verifier` и своими учётными данными клиента на token endpoint.
7. Keycloak сверяет verifier с challenge и секрет клиента и возвращает access-, ID- и refresh-токены.
8. Приложение проверяет ID token (подпись, `iss`, `aud`, `nonce`) и создаёт свою сессию для пользователя.
9. Приложение вызывает API с `Authorization: Bearer <access_token>`.
10. API проверяет JWT по публичным ключам realm'а.
11. API возвращает данные.

- Code из шага 4 бесполезен без PKCE verifier и секрета клиента, которые отправляются на шаге 6. `state` защищает callback от поддельных запросов; `nonce` привязывает полученный ID token к этому входу.
- Шаги 9–11 повторяются для каждого вызова API, пока access-токен не истечёт; затем приложение использует refresh-токен на token endpoint, без участия браузера.

### Типы grant: какой поток для какого приложения
| Grant | Значение `grant_type` | Пользователь есть? | Для чего | Переключатель клиента в Keycloak |
|---|---|---|---|---|
| Authorization code + PKCE | `authorization_code` | да | веб-приложения, BFF, SPA, мобильные | Standard flow |
| Client credentials | `client_credentials` | нет | сервис-сервис, пакетные задачи | Service accounts roles |
| Refresh token | `refresh_token` | нет (повторно использует вход) | обновление истёкших access-токенов | всегда включён |
| Device authorization | `urn:ietf:params:oauth:grant-type:device_code` | да, на другом устройстве | телевизоры, CLI: показывается код, пользователь подтверждает на телефоне | OAuth 2.0 Device Authorization Grant |
| Token exchange (RFC 8693) | `urn:ietf:params:oauth:grant-type:token-exchange` | косвенно | API вызывает другой API от имени пользователя, с более узким токеном вместо проброса токена пользователя везде | Standard token exchange |
| Password (ROPC) | `password` | да | только тесты; устарел в OAuth 2.1 | Direct access grants |
| Implicit | (response type `token`) | да | ни для чего; устарел и небезопасен | Implicit flow |

- **Конфиденциальные и публичные клиенты:** конфиденциальный клиент работает на сервере и аутентифицируется секретом, подписанным JWT (`private_key_jwt`) или mTLS. Публичный клиент (браузерное SPA, мобильное приложение, CLI) не может хранить секрет, поэтому полагается только на PKCE. Это задаёт переключатель *Client authentication* в Keycloak.
- **PKCE** (RFC 7636): клиент создаёт случайный `code_verifier`, отправляет его хеш (`code_challenge`, метод `S256`) с редиректом на вход и предъявляет исходный verifier при обмене code. Украденный code бесполезен без verifier. Используй PKCE для каждого клиента, включая конфиденциальные.
- В Spring client credentials — это `spring-security-oauth2-client` с `ClientRegistration` и `OAuth2AuthorizedClientManager`, который получает, кеширует и добавляет токен к вызовам `RestClient`/`WebClient`.

### Токены
| Токен | Определён в | Аудитория | Содержит | Время жизни в Keycloak (по умолчанию) |
|---|---|---|---|---|
| Access-токен | OAuth 2.0 | API (resource servers) | subject, scopes, роли, audience | 5 мин |
| ID token | OIDC | приложение-клиент | кто вошёл, когда, как | 5 мин |
| Refresh-токен | OAuth 2.0 | только сервер авторизации | для приложения непрозрачен; нужен, чтобы получать новые токены | до пределов SSO-сессии |

Token endpoint возвращает их вместе в JSON:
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
- API получает access-токен в `Authorization: Bearer <access_token>`. Кто держит bearer-токен, тот и может его использовать, поэтому он передаётся только по HTTPS и никогда не попадает в логи.

#### Устройство JWT
Токены Keycloak — это **JWT** (RFC 7519): три части в Base64URL, соединённые точками, `header.payload.signature` ([[jwt-authentication]]).
```json
// header
{ "alg": "RS256", "typ": "JWT", "kid": "Xk2..." }

// payload (claims) access-токена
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

| Стандартный claim | Смысл |
|---|---|
| `iss` | издатель (issuer): кто создал токен (URL realm'а) |
| `sub` | субъект: стабильный id пользователя |
| `aud` | аудитория: для кого токен |
| `azp` | авторизованная сторона: клиент, который его запросил |
| `exp`, `iat`, `nbf` | истечение, время выпуска, «не раньше» (секунды от epoch) |
| `scope` | выданные scopes |
| `nonce` | только ID token: повторяет nonce из запроса на вход (защита от повтора) |
| `auth_time`, `acr`, `amr` | ID token: когда и насколько надёжно пользователь аутентифицировался |

#### Как API проверяет JWT
1. Разбить токен и прочитать `kid` из заголовка; принимать только алгоритмы из разрешённого списка (никогда `none`).
2. Получить публичные ключи realm'а с эндпоинта JWKS (с кешем) и проверить подпись ключом с id `kid`.
3. Проверить, что `iss` равен ожидаемому URL realm'а.
4. Проверить `exp` / `nbf` по часам (небольшой сдвиг допустим).
5. Проверить, что `aud` содержит этот API.
6. Только после этого доверять claims для авторизации.

- Resource server в Spring Security делает шаги 1–5 за тебя; шаг 6 (роли, scopes) пишешь ты. Поскольку проверка локальная, JWT остаётся действительным до истечения, даже если пользователь вышел. Альтернатива — **непрозрачный токен (opaque token)**, который проверяется на каждом запросе через эндпоинт **introspection** (RFC 7662).

### Scopes, claims и согласие
**Scope** — именованное разрешение, которое запрашивает клиент (`scope=openid profile orders.read`); **claim** — единица информации внутри токена (`email`, `roles`). Запрошенные scopes определяют, какие claims попадут в токены.

| Стандартный scope OIDC | Добавляет claims |
|---|---|
| `openid` | обязателен, чтобы запрос был OIDC; `sub` и ID token |
| `profile` | `name`, `given_name`, `family_name`, `preferred_username`, `locale`, … |
| `email` | `email`, `email_verified` |
| `address` | `address` |
| `phone` | `phone_number`, `phone_number_verified` |
| `offline_access` | долгоживущий offline refresh-токен |

- В Keycloak scopes — это **client scopes**, а claims создают **protocol mappers**. Роли не входят в стандарт OIDC; Keycloak добавляет их своим scope `roles`.
- **Согласие (consent)** — экран «Разрешить *приложению* доступ к вашему профилю?». Он важен для сторонних приложений; для своих приложений Keycloak обычно его пропускает (*Consent required* выключен у клиента).

### Discovery, эндпоинты и logout
Провайдеры OIDC публикуют **документ обнаружения (discovery document)** по адресу `<issuer>/.well-known/openid-configuration`: JSON-файл со всеми URL эндпоинтов, поддерживаемыми алгоритмами и scopes. Spring читает его, когда задан только `issuer-uri`, поэтому этого одного свойства достаточно.

| Эндпоинт | Канал | Что там происходит |
|---|---|---|
| Authorization | front (браузер) | пользователь входит; клиент получает authorization code |
| Token | back | клиент обменивает code, refresh-токен или учётные данные на токены |
| UserInfo | back | возвращает claims пользователя по access-токену |
| JWKS | back | публичные ключи для проверки подписей токенов |
| Introspection | back | сообщает, активен ли токен, и его claims |
| Revocation | back | отзывает refresh- или access-токен |
| End session (logout) | front | завершает SSO-сессию, затем перенаправляет обратно |

Выход из приложения — это не выход из Keycloak: SSO-сессия оставляет пользователя вошедшим для следующего приложения. OIDC определяет три способа logout:
- **RP-initiated logout:** приложение перенаправляет браузер на end-session endpoint с `id_token_hint` и `post_logout_redirect_uri`; Keycloak завершает SSO-сессию.
- **Back-channel logout:** Keycloak отправляет POST с подписанным *logout token* на logout URL каждого приложения, чтобы они тоже сбросили свои сессии.
- **Front-channel logout:** то же уведомление через скрытые iframe в браузере (менее надёжно; блокируется правилами cookie в некоторых браузерах).

### Глоссарий
| Термин | Смысл |
|---|---|
| Access-токен | учётные данные, которые принимает API; короткоживущий |
| `acr` | класс контекста аутентификации: насколько надёжно вошёл пользователь (для step-up) |
| Audience (`aud`) | для кого предназначен токен |
| Authorization code | одноразовый код из редиректа браузера, обменивается на токены |
| Bearer-токен | токен, которым может воспользоваться любой, кто его держит |
| BFF | backend-for-frontend: сервер, который хранит токены и отдаёт браузеру только cookie |
| Claim | факт «имя/значение» внутри токена |
| Client | приложение, зарегистрированное на сервере авторизации |
| Конфиденциальный / публичный клиент | может / не может хранить секрет |
| DPoP | привязывает токен к ключу клиента, чтобы украденный токен нельзя было повторно использовать |
| Grant | способ получения токенов |
| ID token | токен OIDC с описанием вошедшего пользователя, для клиента |
| Introspection | запрос к серверу, действителен ли токен |
| Issuer (`iss`) | сервер авторизации, создавший токен (URL realm'а Keycloak) |
| JWKS | JSON Web Key Set: публичные ключи подписи сервера |
| JWT | формат подписанного JSON-токена: header.payload.signature |
| Nonce | случайное значение, привязывающее ID token к одному запросу на вход |
| Opaque token | случайная строка без читаемого содержимого; проверяется через introspection |
| PAR | Pushed Authorization Requests: параметры входа сначала отправляются по back channel |
| PKCE | code verifier/challenge, которые защищают authorization code |
| Redirect URI | куда сервер авторизации возвращает браузер с code |
| Refresh-токен | позволяет клиенту получать новые access-токены без нового входа |
| Resource server | API, который принимает access-токены |
| Scope | именованное разрешение, которое запрашивает клиент |
| `state` | случайное значение, связывающее callback с запросом (защита от CSRF) |
| `sub` | стабильный идентификатор пользователя |
| UserInfo | эндпоинт, возвращающий claims о пользователе |

## Подводные камни
- Отправка ID token в API как bearer-токена: он предназначен клиенту, его `aud` — клиент, и корректный API его отклонит.
- Implicit flow или password grant для реальных пользователей: оба устарели в OAuth 2.1; используй authorization code + PKCE.
- Отказ от PKCE, потому что клиент конфиденциальный: PKCE защищает и конфиденциальных клиентов от подмены code.
- Нет проверки `aud`: тогда твой API принимает токен, выпущенный для другого API того же realm'а.
- Выход из приложения считают выходом из Keycloak: без RP-initiated logout SSO-сессия сразу же снова впускает пользователя.
- Bearer-токены в логах или в URL: любой, кто прочитает лог, может пользоваться ими до истечения ([[api-security-checklist]]).
- Связанное: [[mtls-and-service-to-service-auth]], [[cookies-sessions-and-cors]].
