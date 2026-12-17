---
title: Идентичность рабочей нагрузки и проблема secret zero
tags: [security, secrets, vault, kubernetes, identity]
learned: 2026-12-17
---
## Кратко
У менеджера секретов есть проблема начальной загрузки: чтобы получить секреты, приложение сначала должно в нём аутентифицироваться, а хранение этих учётных данных где-либо просто сдвигает проблему на шаг назад. Эти первые учётные данные называют **secret zero** («секрет ноль»). Решение — заменить хранимый секрет **идентичностью, за которую ручается платформа, запустившая рабочую нагрузку**: токеном service account в Kubernetes, подписанным кластером, IAM-ролью в облаке, сертификатом SPIFFE. Vault проверяет идентичность, сопоставляет её с узкой ролью и выдаёт короткоживущие учётные данные. Украденный токен идентичности тогда ограничен по правам, времени жизни и аудитории.

## Основное
### Проблема
- Статический токен Vault в переменной окружения ничем не лучше пароля БД в этой переменной: кто прочитал окружение, получил токен, а токен получает пароль ([[secrets-management]]).
- Та же идея, что у SIM-карты: оператор записывает ключ в карту при персонализации, и сеть доверяет карте, потому что её выпустил оператор. Пользователь никогда не вводит пароль. Здесь «оператор» — платформа, которая запустила процесс.

### Поток аутентификации в Kubernetes
1. Pod работает с `serviceAccountName: kyc-service`. Kubelet монтирует в него токен: **JWT**, подписанный приватным ключом кластера ([[jwt-authentication]]).
2. Приложение (Spring Cloud Vault, `authentication: KUBERNETES`) отправляет этот JWT в `auth/kubernetes/login` Vault вместе с именем роли.
3. Vault проверяет подпись **публичным** ключом кластера (JWKS) или спрашивает Kubernetes API (TokenReview), затем сверяет claims с ролью.
4. Vault возвращает свой токен с узкой политикой (`kyc-read`) и TTL.
5. Приложение читает `database/creds/kyc-app`; database engine Vault создаёт роль Postgres, действующую около часа, и отзывает её, когда заканчивается lease ([[database-security-and-permissions]]).

### Claims, которые проверяет Vault
| Claim | Значение | Почему важен |
|---|---|---|
| `iss` | URL издателя кластера | принимаются только токены этого кластера |
| `sub` | `system:serviceaccount:kyc:kyc-service` | **кто** вызывает; в роли привязан к namespace + service account |
| `aud` | `vault` | **для кого токен**: его нельзя повторно использовать против других сервисов, а их токены нельзя использовать здесь |
| `exp` | около 1 часа, kubelet обновляет | украденный токен умирает сам |
| `kubernetes.io` (привязка к pod) | имя и UID pod | токен становится недействительным, когда pod удалён |

### Что даёт украденный токен
- **Права**: только политика роли KYC. Не секреты eSIM, не права администратора Vault (минимальные привилегии).
- **Время жизни**: `exp` токена, и пользователь БД, которого он получает, тоже истекает.
- **Аудитория**: принимается только Vault.
- **Расположение**: токен — файл внутри pod. Тот, кто может его прочитать, уже контролирует pod и всё равно мог бы снять дамп пароля из памяти ([[jvm-process-hardening]]), поэтому токен почти не добавляет нового риска.
- **Заметность**: каждый вход и каждое чтение есть в журнале аудита Vault.

### Без Kubernetes: AppRole
- У Docker Compose на виртуальной машине нет платформы, которая могла бы поручиться за приложение. Метод **AppRole** в Vault делит учётные данные на две части: `role_id` (не секрет, может лежать в конфигурации) и `secret_id` (секрет, короткий TTL, одноразовый, по желанию привязан к CIDR).
- Job deploy в CI доставляет `secret_id` как **response-wrapped** токен: его можно развернуть ровно один раз, поэтому если приложение находит его уже развёрнутым, кто-то его перехватил, и это повод для тревоги.
- В облаке методы аутентификации AWS, GCP и Azure используют IAM-идентичность инстанса так же, как Kubernetes использует service account.

### Динамические учётные данные БД
- Каждый инстанс получает свою роль Postgres с TTL. Утекший пароль истекает сам, а в логах БД видно, какой инстанс его использовал.
- Пока приложение работает, lease продлевается; когда достигнут максимальный TTL, приложение должно перейти на новые учётные данные. Держи `maxLifetime` у HikariCP меньше TTL учётных данных, чтобы старые соединения вовремя пересоздавались.

## Пример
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

## Подводные камни
- Долгоживущий root- или сервисный токен Vault в переменной окружения «для простоты»: secret zero не решён, а только переименован.
- Роли, привязанные к `*` namespaces или service accounts: любой pod в кластере становится «сервисом KYC».
- Использовать для Vault токен service account по умолчанию: его аудитория — Kubernetes API, поэтому токен, украденный из трафика к Vault, работает и против API. Проецируй отдельный токен с `audience: vault`.
- Vault как единая точка отказа при старте: запускай его в режиме высокой доступности или используй Vault Agent с кэшем, чтобы перезапуск не зависел от того, доступен ли Vault именно в эту секунду.
- Связанные заметки: [[secrets-management]] о том, где секретам быть нельзя, [[mtls-and-service-to-service-auth]] об идентичности рабочей нагрузки на основе сертификатов.
