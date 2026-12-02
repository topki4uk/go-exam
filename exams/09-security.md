# 9. Безопасность

Безопасность — не отдельная библиотека, а набор решений на всех уровнях: аутентификация, авторизация, транспорт, хранение секретов, валидация ввода и защита от типовых атак. На собеседовании проверяют понимание JWT/OAuth2, хеширования паролей, OWASP Top 10 и конкретных ошибок в Go-коде.

## 9.1. Аутентификация и авторизация

- **Аутентификация** (authn) — кто ты? Проверка личности.
- **Авторизация** (authz) — что тебе можно? Проверка прав.

Это разные вещи. Пользователь может быть аутентифицирован, но не иметь доступа к ресурсу (`401` vs `403`).

### Сессии

Серверная сессия:

1. Логин.
2. Сервер создаёт случайный session ID.
3. Хранит данные в Redis/БД.
4. Отдаёт cookie `HttpOnly; Secure; SameSite=Lax`.
5. На каждом запросе ищет сессию по ID.

Плюсы: мгновенный отзыв, данные не у клиента. Минусы: нужен store, нагрузка на него, сложнее горизонтально масштабировать без общего хранилища.

### JWT

JWT (JSON Web Token) — подписанный токен с утверждениями (claims).

Структура: `header.payload.signature`, каждая часть — base64url.

```text
eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9
.
eyJzdWIiOiI0MiIsImV4cCI6MTcwMDAwMDAwMH0
.
<signature>
```

Header:

```json
{"alg": "RS256", "typ": "JWT", "kid": "key-1"}
```

Payload:

```json
{"sub": "42", "iss": "auth.example.com", "aud": "api", "exp": 1700000000, "iat": 1699996400}
```

Важно:

- JWT **подписан**, но не зашифрован: payload читается всеми;
- нельзя класть секреты и чувствительные данные;
- `alg: none` и подмена алгоритма — классическая уязвимость; всегда проверяйте допустимые алгоритмы;
- проверяйте `exp`, `nbf`, `iss`, `aud`;
- токен нельзя отозвать до истечения без дополнительного хранилища;
- access token делайте короткоживущим, refresh token — долгоживущим и храните безопасно;
- ключи подписи нужно ротировать, `kid` помогает выбрать ключ.

```go
import (
    "crypto/rsa"

    "github.com/golang-jwt/jwt/v5"
)

func parseToken(tokenString string, key *rsa.PublicKey) (*jwt.Token, error) {
    return jwt.Parse(tokenString, func(t *jwt.Token) (any, error) {
        return key, nil
    },
        jwt.WithValidMethods([]string{"RS256"}),
        jwt.WithIssuer("auth.example.com"),
        jwt.WithAudience("api"),
        jwt.WithExpirationRequired(),
    )
}
```

Для публичных клиентов JWT часто хранят в памяти, а refresh token — в `HttpOnly` cookie. `localStorage` доступен любому XSS.

### OAuth2

OAuth2 — протокол делегированной авторизации. Роли:

- **resource owner** — пользователь;
- **client** — приложение;
- **authorization server** — выдаёт токены;
- **resource server** — API, принимает токены.

Основные flow:

| Flow | Когда использовать |
|------|--------------------|
| Authorization Code + PKCE | веб-приложения, SPA, мобильные |
| Client Credentials | сервис-сервис, без пользователя |
| Device Code | устройства без браузера |
| Implicit | устарел, не использовать |
| Password (ROPC) | устарел, не использовать |

Authorization Code + PKCE:

1. Клиент генерирует `code_verifier` и `code_challenge`.
2. Отправляет пользователя на authorization server.
3. Получает `code`.
4. Обменивает `code` + `code_verifier` на токены.

OIDC (OpenID Connect) — надстройка над OAuth2 для аутентификации. Добавляет ID token (JWT) с данными пользователя.

Не путайте: OAuth2 — про доступ, OIDC — про личность.

### Права и доступ

- проверяйте владение объектом (IDOR): `GET /orders/42` должен проверять, что заказ принадлежит пользователю;
- deny by default;
- не полагайтесь на скрытые поля UI;
- используйте роли/разрешения на сервере;
- логируйте отказы в доступе.

## 9.2. Хеширование паролей

Пароли нельзя хранить в открытом виде, шифровать обратимо или хешировать быстрыми функциями (`MD5`, `SHA-1`, `SHA-256`) без соли и растяжения.

### bcrypt

```go
import "golang.org/x/crypto/bcrypt"

func hashPassword(password string) ([]byte, error) {
    return bcrypt.GenerateFromPassword([]byte(password), bcrypt.DefaultCost)
}

func checkPassword(hash []byte, password string) bool {
    return bcrypt.CompareHashAndPassword(hash, []byte(password)) == nil
}
```

- соль встроена в хеш;
- cost регулирует время вычисления (обычно 10–12+);
- длина пароля ограничена 72 байтами;
- при росте мощности железа cost повышают.

### Argon2id

```go
import "golang.org/x/crypto/argon2"

func hashArgon2(password string, salt []byte) []byte {
    return argon2.IDKey([]byte(password), salt, 1, 64*1024, 4, 32)
}
```

Параметры:

- `time` — число итераций;
- `memory` — память в КиБ;
- `threads` — параллелизм;
- `keyLen` — длина результата.

Argon2id — современный выбор, победитель Password Hashing Competition. Параметры подбирают под сервер (например, 64 МБ, 1–3 итерации).

### Pepper

Дополнительный секрет, добавляемый к паролю перед хешированием и хранимый отдельно (в KMS/секрет-менеджере). Полезен, но не заменяет соль и медленный хеш.

### Чего не делать

- `md5(password)`;
- `sha256(password)` без соли;
- общий salt на всех;
- хранить пароль в логах;
- сравнивать хеши обычным `==` (для секретов лучше constant-time, хотя для bcrypt это делает сама функция).

## 9.3. TLS, HTTPS, сертификаты

TLS обеспечивает:

- шифрование;
- целостность;
- аутентификацию сервера (и клиента при mTLS).

HTTPS — HTTP поверх TLS.

```go
srv := &http.Server{
    Addr:    ":443",
    Handler: mux,
    TLSConfig: &tls.Config{
        MinVersion: tls.VersionTLS12,
    },
}
log.Fatal(srv.ListenAndServeTLS("cert.pem", "key.pem"))
```

Правила:

- `MinVersion` не ниже TLS 1.2, лучше 1.3;
- сертификат должен быть валидным и от доверенного CA;
- используйте Let's Encrypt/ACME для автоматической ротации;
- HSTS (`Strict-Transport-Security`) заставляет браузер ходить только по HTTPS;
- mTLS — взаимная аутентификация клиента и сервера;
- не отключайте проверку сертификата (`InsecureSkipVerify: true`) в production.

### Проверка сертификата

Клиент Go по умолчанию проверяет цепочку и hostname. Если используется приватный CA, добавьте его в `RootCAs`, а не отключайте проверку.

```go
pool := x509.NewCertPool()
pool.AppendCertsFromPEM(caPEM)

client := &http.Client{
    Transport: &http.Transport{
        TLSClientConfig: &tls.Config{
            RootCAs:    pool,
            MinVersion: tls.VersionTLS12,
        },
    },
}
```

## 9.4. OWASP Top 10

OWASP Top 10 — список наиболее критичных рисков веб-приложений. Категории меняются, но суть остаётся.

### A01. Broken Access Control

Пользователь получает доступ к чужим данным или действиям.

Пример: `GET /api/orders/42` возвращает заказ, не проверяя `user_id`.

Защита:

- проверять права на каждый объект;
- deny by default;
- не полагаться на ID в URL как на доказательство владения;
- тесты на IDOR.

### A02. Cryptographic Failures

Слабые алгоритмы, отсутствие шифрования, неправильное хранение секретов.

Защита:

- TLS везде;
- bcrypt/argon2 для паролей;
- `crypto/rand` для токенов;
- не изобретать криптографию.

### A03. Injection

SQL-инъекции, командные инъекции, LDAP, XPath, шаблоны.

```go
// плохо
query := "SELECT * FROM users WHERE email = '" + email + "'"

// хорошо
row := db.QueryRowContext(ctx, "SELECT * FROM users WHERE email = $1", email)
```

Защита:

- параметризованные запросы;
- не собирать SQL/команды из пользовательского ввода;
- whitelist для имён таблиц/колонок;
- `exec.Command` с отдельными аргументами, без `sh -c`;
- экранирование в шаблонах.

### A04. Insecure Design

Ошибки архитектуры: отсутствие лимитов, доверие клиенту, небезопасные бизнес-процессы.

Защита: threat modeling, лимиты, разделение прав, fail-safe defaults.

### A05. Security Misconfiguration

Открытые debug-порты, дефолтные пароли, лишние права, подробные ошибки.

Защита:

- минимальные привилегии;
- закрытые порты;
- отключить debug в production;
- не отдавать stack trace;
- обновлять зависимости.

### A06. Vulnerable and Outdated Components

Устаревшие библиотеки с известными CVE.

Защита: `govulncheck`, Dependabot/Renovate, регулярные обновления, SBOM.

### A07. Identification and Authentication Failures

Слабые пароли, отсутствие rate limiting, небезопасные сессии, утечка токенов.

Защита: MFA, лимиты попыток, безопасные cookie, короткоживущие токены, ротация.

### A08. Software and Data Integrity Failures

Подмена зависимостей, небезопасная десериализация, CI/CD без проверки.

Защита: checksums, подписи, lock-файлы, доверенные registry, подпись артефактов.

### A09. Security Logging and Monitoring Failures

Атаку не замечают, потому что нет логов и алертов.

Защита: логировать входы, отказы, изменения прав; не логировать пароли/токены; алерты на аномалии.

### A10. SSRF

Сервер по пользовательскому URL ходит во внутреннюю сеть.

```go
// опасно: пользователь может указать http://169.254.169.254/...
resp, err := http.Get(userURL)
```

Защита:

- allowlist доменов/схем;
- запрет приватных IP и metadata-адресов;
- отдельный egress-прокси;
- не следовать редиректам вслепую;
- таймауты и лимиты.

## 9.5. XSS, CSRF, SSRF

### XSS

Внедрение JavaScript в страницу.

- **Stored XSS** — скрипт сохранён в БД.
- **Reflected XSS** — скрипт приходит в параметре.
- **DOM XSS** — скрипт выполняется в браузере.

Защита:

- контекстное экранирование (`html/template` в Go);
- CSP (`Content-Security-Policy`);
- `HttpOnly` cookie;
- не вставлять пользовательский HTML без санитайзера.

```go
import "html/template"

// html/template экранирует по контексту
t := template.Must(template.New("x").Parse(`<p>{{.}}</p>`))
t.Execute(w, userInput)
```

`text/template` **не** экранирует HTML — используйте его только для не-HTML текста.

### CSRF

Сторонний сайт заставляет браузер пользователя отправить запрос с его cookie.

Защита:

- `SameSite=Lax/Strict`;
- CSRF-токен;
- проверка `Origin`/`Referer`;
- не использовать GET для изменений;
- не полагаться на `HttpOnly` как на защиту от CSRF.

### SSRF

Описано выше. Особенно опасно в облаке, где metadata-сервис доступен по `169.254.169.254`.

## 9.6. CORS как часть безопасности браузера

CORS не аутентифицирует и не авторизует. Это механизм, который **ослабляет** same-origin policy для доверенных origin.

Типичные ошибки:

- `Access-Control-Allow-Origin: *` вместе с credentials;
- отражение любого `Origin` без проверки;
- отсутствие `Vary: Origin`;
- разрешение всех методов/заголовков;
- доверие CORS вместо проверки прав на сервере.

CORS защищает браузер пользователя, но не API от прямых запросов (curl, серверные клиенты). Авторизацию нужно делать на сервере.

## 9.7. Секреты в конфигурации

Плохо:

- пароли в git;
- секреты в Docker-образе;
- секреты в логах;
- передача секретов в command-line args (видны в `ps`);
- один общий секрет на все окружения.

Хорошо:

- переменные окружения для локальной разработки;
- secret manager (Vault, AWS Secrets Manager, Kubernetes Secrets + шифрование);
- ротация;
- минимальные права;
- разные секреты для dev/stage/prod;
- `.env` в `.gitignore`;
- сканирование секретов в CI (`gitleaks`, `trufflehog`).

В Go конфиг часто собирают через `env` + `flag` или библиотеки (`viper`, `envconfig`, `cleanenv`). Секреты не должны иметь дефолтных значений в production.

## 9.8. Rate limiting

Защищает от брутфорса, скрейпинга и DoS.

- token bucket на IP/пользователя/API-ключа;
- отдельные лимиты на логин и чувствительные операции;
- `429 Too Many Requests` + `Retry-After`;
- распределённый лимитер в Redis;
- не хранить пароли/токены в ключах логов.

```go
type bucket struct {
    tokens float64
    last   time.Time
}

func (b *bucket) allow(rate, burst float64, now time.Time) bool {
    elapsed := now.Sub(b.last).Seconds()
    b.tokens = min(burst, b.tokens+elapsed*rate)
    b.last = now

    if b.tokens < 1 {
        return false
    }
    b.tokens--
    return true
}
```

## 9.9. Валидация входных данных

- allowlist, а не blocklist;
- ограничивайте длину и размер тела;
- проверяйте типы, диапазоны, форматы;
- нормализуйте Unicode/пути;
- не доверяйте `Content-Type` и расширению файла;
- для загрузок проверяйте сигнатуру, размер, храните вне webroot;
- ограничивайте глубину JSON/XML;
- отключайте XXE в XML-парсерах;
- для путей используйте `filepath.Clean` + проверку, что результат внутри базовой директории.

```go
func safeJoin(base, name string) (string, error) {
    p := filepath.Join(base, filepath.Clean("/"+name))
    if !strings.HasPrefix(p, filepath.Clean(base)+string(os.PathSeparator)) {
        return "", errors.New("path traversal")
    }
    return p, nil
}
```

## 9.10. Безопасность в Go: чек-лист

- `html/template` для HTML, `text/template` — только для текста.
- Параметризованные SQL-запросы.
- `crypto/rand` для токенов, не `math/rand`.
- `bcrypt`/`argon2id` для паролей.
- `http.MaxBytesReader` для тел запросов.
- `tls.Config{MinVersion: tls.VersionTLS12}`.
- `HttpOnly`, `Secure`, `SameSite` для cookie.
- `subtle.ConstantTimeCompare` для сравнения секретов.
- `govulncheck` в CI.
- Не логировать секреты и PII.
- Таймауты на всех внешних вызовах.
- Не отключать проверку TLS-сертификата.

```go
import "crypto/subtle"

if subtle.ConstantTimeCompare([]byte(got), []byte(want)) != 1 {
    return errors.New("invalid token")
}
```

## 9.11. Частые вопросы

1. Чем аутентификация отличается от авторизации?
2. Чем сессии отличаются от JWT?
3. Можно ли отозвать JWT?
4. Почему нельзя хранить пароли в SHA-256?
5. Зачем соль и cost в bcrypt?
6. Чем bcrypt отличается от argon2id?
7. Что такое OAuth2 и какие flow актуальны?
8. Чем OIDC отличается от OAuth2?
9. Что такое XSS, CSRF, SSRF?
10. Почему CORS не заменяет авторизацию?
11. Как хранить секреты?
12. Как защититься от SQL-инъекций?
13. Зачем rate limiting?
14. Какие ошибки TLS самые опасные?

## 9.12. Источники

- OWASP Top 10: <https://owasp.org/www-project-top-ten/>
- OWASP Cheat Sheet Series: <https://cheatsheetseries.owasp.org/>
- OWASP. Password Storage Cheat Sheet: <https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html>
- OWASP. SQL Injection Prevention: <https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html>
- OWASP. CSRF Prevention: <https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html>
- RFC 7519. JWT: <https://datatracker.ietf.org/doc/html/rfc7519>
- RFC 6749. OAuth 2.0: <https://datatracker.ietf.org/doc/html/rfc6749>
- RFC 7636. PKCE: <https://datatracker.ietf.org/doc/html/rfc7636>
- `golang.org/x/crypto/bcrypt`: <https://pkg.go.dev/golang.org/x/crypto/bcrypt>
- `golang.org/x/crypto/argon2`: <https://pkg.go.dev/golang.org/x/crypto/argon2>
- MDN. SameSite cookies: <https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie/SameSite>
- Репозиторий курса: <https://github.com/MaxHayter/mipt-mts-golang-autumn-2026>
