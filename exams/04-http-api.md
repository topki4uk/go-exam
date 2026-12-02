# 4. HTTP-разработка и проектирование API

Эта тема — про то, как правильно использовать HTTP: методы, статусы, заголовки, CORS, cookies и принципы проектирования API. На собеседовании любят вопросы про идемпотентность, разницу REST/RPC/GraphQL и типичные ошибки API.

## 4.1. HTTP-методы

| Метод | Назначение | Безопасный | Идемпотентный | Тело запроса |
|-------|------------|------------|---------------|--------------|
| `GET` | получить ресурс | да | да | обычно нет |
| `HEAD` | получить заголовки без тела | да | да | нет |
| `OPTIONS` | узнать возможности/CORS preflight | да | да | нет |
| `POST` | создать ресурс / выполнить действие | нет | нет | да |
| `PUT` | заменить ресурс целиком (или создать по известному URI) | нет | да | да |
| `PATCH` | частично изменить ресурс | нет | не гарантируется | да |
| `DELETE` | удалить ресурс | нет | да | обычно нет |
| `TRACE` | диагностика (обычно отключён) | да | да | нет |

### Безопасность

Безопасный метод не меняет состояние сервера. `GET` не должен создавать, удалять или модифицировать данные. Это важно для кешей, краулеров, предзагрузки браузером и повторных запросов.

Плохо:

```http
GET /users/42/delete
```

Хорошо:

```http
DELETE /users/42
```

### Идемпотентность

Идемпотентный метод можно повторить несколько раз, и результат будет таким же, как после одного вызова. Это не значит, что ответ одинаковый: важно состояние сервера.

- `PUT /users/42` с одним и тем же телом можно повторять;
- `DELETE /users/42` повторять можно: первый удалит, второй вернёт 404, но состояние уже удалённое;
- `POST /orders` при повторе создаст два заказа — не идемпотентно.

Если нужна идемпотентность `POST`, используют `Idempotency-Key`: клиент присылает уникальный ключ, сервер запоминает результат и при повторе возвращает тот же ответ.

### `PUT` vs `PATCH`

`PUT` заменяет ресурс целиком. Если клиент не передал поле, оно должно стать пустым/нулевым (или запрос отклонён).

`PATCH` меняет только переданные поля. Формат тела зависит от API: JSON Merge Patch (`application/merge-patch+json`) или JSON Patch (`application/json-patch+json`).

```http
PATCH /users/42
Content-Type: application/merge-patch+json

{"email": "new@example.com"}
```

## 4.2. Заголовки и content negotiation

### Основные заголовки запроса

| Заголовок | Смысл |
|-----------|-------|
| `Host` | целевой хост |
| `Authorization` | credentials (Bearer, Basic) |
| `Content-Type` | тип тела запроса |
| `Accept` | какие типы ответа клиент готов принять |
| `Accept-Encoding` | поддерживаемые сжатия (`gzip`, `br`) |
| `Accept-Language` | предпочтительные языки |
| `If-None-Match` | условный запрос по ETag |
| `If-Modified-Since` | условный запрос по времени |
| `Idempotency-Key` | ключ идемпотентности (не стандарт HTTP, но распространён) |
| `X-Request-ID` | идентификатор запроса для трассировки |

### Основные заголовки ответа

| Заголовок | Смысл |
|-----------|-------|
| `Content-Type` | тип тела ответа |
| `Content-Length` | длина тела |
| `Cache-Control` | правила кеширования |
| `ETag` | версия ресурса |
| `Last-Modified` | время последнего изменения |
| `Location` | адрес созданного ресурса или редиректа |
| `Set-Cookie` | установить cookie |
| `Retry-After` | когда повторить запрос (429/503) |

### Content negotiation

Клиент сообщает, что умеет:

```http
Accept: application/json
Accept-Language: ru-RU, ru;q=0.9, en;q=0.8
```

Сервер выбирает формат и отвечает:

```http
Content-Type: application/json; charset=utf-8
Vary: Accept, Accept-Language
```

`Vary` сообщает кешам, что ответ зависит от указанных заголовков. Если сервер отдаёт разный ответ в зависимости от `Accept`, без `Vary` кеш может перепутать версии.

### Условные запросы и кеширование

```http
GET /users/42
If-None-Match: "v42"
```

Если версия не изменилась:

```http
HTTP/1.1 304 Not Modified
ETag: "v42"
```

`304` не содержит тела и экономит трафик. `Cache-Control` управляет временем жизни:

```http
Cache-Control: public, max-age=60
Cache-Control: no-store
Cache-Control: private, max-age=0, must-revalidate
```

## 4.3. Коды ответов

Коды делятся на классы:

- `1xx` — информационные;
- `2xx` — успех;
- `3xx` — перенаправление;
- `4xx` — ошибка клиента;
- `5xx` — ошибка сервера.

Частые коды в API:

| Код | Когда использовать |
|-----|--------------------|
| `200 OK` | успешное чтение/обновление |
| `201 Created` | ресурс создан, есть `Location` |
| `202 Accepted` | запрос принят в асинхронную обработку |
| `204 No Content` | успех без тела (например, DELETE) |
| `304 Not Modified` | условный GET, ресурс не изменился |
| `400 Bad Request` | некорректный синтаксис/параметры |
| `401 Unauthorized` | не аутентифицирован |
| `403 Forbidden` | аутентифицирован, но нет прав |
| `404 Not Found` | ресурс не найден |
| `405 Method Not Allowed` | метод не поддерживается, нужен `Allow` |
| `409 Conflict` | конфликт состояния (дубликат, версия) |
| `412 Precondition Failed` | не выполнено условие `If-Match` |
| `415 Unsupported Media Type` | неподдерживаемый `Content-Type` |
| `422 Unprocessable Entity` | синтаксис верный, данные не проходят валидацию |
| `429 Too Many Requests` | превышен rate limit |
| `500 Internal Server Error` | неожиданная ошибка сервера |
| `502 Bad Gateway` | некорректный ответ upstream |
| `503 Service Unavailable` | сервис временно недоступен |
| `504 Gateway Timeout` | upstream не ответил вовремя |

Не отдавайте `500` на ошибки валидации и не отдавайте `200` с `{"error": ...}` — это ломает клиентов, мониторинг и кеши.

## 4.4. CORS

CORS (Cross-Origin Resource Sharing) — механизм браузера, который разрешает или запрещает JavaScript с одного origin читать ответы с другого.

**Origin** — это схема + хост + порт:

```text
https://example.com:443
http://localhost:3000
```

`https://example.com` и `http://example.com` — разные origin. `example.com` и `api.example.com` — тоже.

### Same-origin policy

По умолчанию браузер не даёт JS с `https://app.example.com` прочитать ответ `https://api.example.com`. Запрос может уйти, но ответ будет скрыт. CORS — способ явно разрешить это.

### Простые запросы

Запрос считается простым, если:

- метод `GET`, `HEAD` или `POST`;
- заголовки только из safelist (`Accept`, `Accept-Language`, `Content-Language`, `Content-Type` с ограничениями);
- `Content-Type` — `application/x-www-form-urlencoded`, `multipart/form-data` или `text/plain`.

Для простого запроса браузер отправляет `Origin`, а сервер отвечает:

```http
Access-Control-Allow-Origin: https://app.example.com
```

### Preflight

Для `PUT`, `DELETE`, `PATCH`, кастомных заголовков или `Content-Type: application/json` браузер сначала отправляет `OPTIONS`:

```http
OPTIONS /users/42
Origin: https://app.example.com
Access-Control-Request-Method: PUT
Access-Control-Request-Headers: content-type, authorization
```

Сервер отвечает:

```http
Access-Control-Allow-Origin: https://app.example.com
Access-Control-Allow-Methods: GET, POST, PUT, DELETE, OPTIONS
Access-Control-Allow-Headers: Content-Type, Authorization
Access-Control-Max-Age: 600
```

Только после успешного preflight браузер отправляет основной запрос.

### Credentials

Для cookies и `Authorization` нужно:

```http
Access-Control-Allow-Credentials: true
Access-Control-Allow-Origin: https://app.example.com
```

Нельзя использовать `Access-Control-Allow-Origin: *` вместе с credentials. Нужно возвращать конкретный origin и добавлять `Vary: Origin`.

### Типичная ошибка

CORS настраивают на сервере, но забывают про preflight. В результате `GET` работает, а `POST` с JSON — нет.

Пример middleware:

```go
func CORS(allowedOrigins map[string]bool, next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        origin := r.Header.Get("Origin")
        if origin != "" {
            w.Header().Add("Vary", "Origin")
        }
        if allowedOrigins[origin] {
            w.Header().Set("Access-Control-Allow-Origin", origin)
            w.Header().Set("Access-Control-Allow-Credentials", "true")
        }

        if r.Method == http.MethodOptions {
            w.Header().Set("Access-Control-Allow-Methods", "GET, POST, PUT, PATCH, DELETE, OPTIONS")
            w.Header().Set("Access-Control-Allow-Headers", "Content-Type, Authorization")
            w.Header().Set("Access-Control-Max-Age", "600")
            w.WriteHeader(http.StatusNoContent)
            return
        }

        next.ServeHTTP(w, r)
    })
}
```

## 4.5. Cookies и сессии

Cookie — небольшой фрагмент данных, который сервер просит браузер сохранить и отправлять обратно.

```http
Set-Cookie: session=abc123; Path=/; HttpOnly; Secure; SameSite=Lax; Max-Age=3600
```

### Атрибуты

| Атрибут | Зачем нужен |
|---------|-------------|
| `HttpOnly` | запрещает доступ из JavaScript — защита от XSS-кражи cookie |
| `Secure` | cookie отправляется только по HTTPS |
| `SameSite=Strict` | не отправляется при cross-site переходах |
| `SameSite=Lax` | отправляется при top-level GET-навигации, не отправляется при cross-site POST |
| `SameSite=None` | отправляется всегда; требует `Secure` |
| `Domain` | домен, для которого действует cookie |
| `Path` | путь, для которого действует cookie |
| `Max-Age` / `Expires` | срок жизни |
| `Partitioned` | CHIPS, изоляция сторонних cookie (современные браузеры) |

`HttpOnly` и `Secure` — обязательный минимум для сессионных cookie. `SameSite=Lax` — хороший дефолт; `None` нужен только для кросс-сайтовых сценариев и требует `Secure`.

### Сессии

Классическая серверная сессия:

1. Пользователь логинится.
2. Сервер создаёт случайный session ID.
3. Сохраняет данные сессии в Redis/БД/памяти.
4. Отдаёт `Set-Cookie: session=<id>; HttpOnly; Secure; SameSite=Lax`.
5. На каждом запросе браузер присылает cookie, сервер находит сессию.

Плюсы: можно мгновенно отозвать сессию, данные не видны клиенту. Минусы: нужен store, сложнее масштабировать без общего хранилища.

### CSRF

CSRF — атака, при которой сторонний сайт заставляет браузер пользователя отправить запрос с его cookie. Защита:

- `SameSite=Lax/Strict`;
- CSRF-токен в форме/заголовке;
- проверка `Origin`/`Referer`;
- не использовать GET для изменяющих операций.

`HttpOnly` не защищает от CSRF: браузер всё равно отправит cookie.

## 4.6. REST, RPC и GraphQL

### REST

REST — архитектурный стиль, а не протокол. Ключевые идеи:

- ресурсы идентифицируются URI;
- единообразный интерфейс (HTTP-методы);
- stateless: каждый запрос содержит всё необходимое;
- кешируемость;
- слоистость;
- клиент-сервер.

Пример:

```http
GET    /users
GET    /users/42
POST   /users
PUT    /users/42
DELETE /users/42
```

Плюсы: понятность, кеширование, инструменты, стандартные коды. Минусы: over-fetching/under-fetching, несколько запросов для связанных данных, сложные действия плохо ложатся в CRUD.

### RPC

RPC — вызов удалённой процедуры. Клиент думает, что вызывает функцию.

```text
CreateUser(request) → response
GetUser(id) → user
```

Плюсы: просто для действий, строгий контракт, эффективные бинарные протоколы (gRPC/protobuf). Минусы: связность с процедурами, хуже кеширование, меньше стандартизации на уровне HTTP.

### GraphQL

GraphQL — язык запросов, обычно один endpoint `POST /graphql`.

```graphql
query {
  user(id: 42) {
    name
    orders(last: 5) {
      id
      total
    }
  }
}
```

Плюсы: клиент сам выбирает поля, меньше over-fetching, одна схема. Минусы: сложность сервера, риск тяжёлых запросов (нужны depth/complexity limits), сложнее HTTP-кеширование, N+1 запросов (решается DataLoader).

### Сравнение

| Критерий | REST | RPC/gRPC | GraphQL |
|----------|------|----------|---------|
| Модель | ресурсы | процедуры | граф данных |
| Транспорт | HTTP | HTTP/2, TCP | HTTP |
| Формат | JSON/XML | protobuf | JSON |
| Кеширование | хорошо | ограничено | сложно |
| Контракт | OpenAPI | .proto | SDL |
| Когда выбирать | публичное CRUD API | внутренние сервисы | гибкие клиенты |

## 4.7. Версионирование API

Основные подходы:

1. **URL-версия**: `/v1/users`, `/v2/users`.
2. **Заголовок**: `Accept: application/vnd.example.v2+json`.
3. **Query-параметр**: `/users?version=2` (менее предпочтительно).

URL-версия проста и заметна. Заголовок чище с точки зрения REST, но сложнее для отладки и кешей. Важно не версионировать каждый чих: ломающие изменения — да, добавление необязательного поля — обычно нет.

Правила совместимости:

- не удаляйте поля без переходного периода;
- не меняйте тип поля;
- не меняйте смысл кода ответа;
- добавляйте новые поля как опциональные;
- документируйте deprecation и сроки.

## 4.8. Пагинация, фильтрация, сортировка

### Offset/limit

```http
GET /users?limit=20&offset=40
```

Плюсы: просто, можно прыгать по страницам. Минусы: при вставках/удалениях элементы сдвигаются, возможны дубли и пропуски; на больших offset БД тратит время.

### Cursor

```http
GET /users?limit=20&cursor=eyJpZCI6NDJ9
```

Курсор кодирует позицию (например, `id` последнего элемента). Плюсы: стабильность, эффективность. Минусы: нельзя произвольно прыгнуть на страницу, курсор нужно правильно кодировать и валидировать.

Ответ стоит дополнять метаданными:

```json
{
  "items": [],
  "next_cursor": "eyJpZCI6NDJ9",
  "has_more": true
}
```

### Фильтрация и сортировка

```http
GET /users?status=active&role=admin&sort=-created_at&limit=20
```

Правила:

- whitelist допустимых полей;
- не подставлять имена полей из запроса в SQL напрямую;
- ограничивать `limit` (например, максимум 100);
- документировать синтаксис сортировки (`-` для убывания);
- для сложных фильтров использовать явный формат, а не самодельный язык.

## 4.9. Валидация и ошибки API

### Валидация

Проверяйте:

- обязательные поля;
- типы и форматы (email, UUID, даты);
- диапазоны и длины;
- допустимые значения enum;
- размер тела;
- неизвестные поля (иногда стоит отклонять).

```go
type CreateUserRequest struct {
    Email string `json:"email"`
    Name  string `json:"name"`
}

func (r CreateUserRequest) Validate() error {
    if !strings.Contains(r.Email, "@") {
        return fmt.Errorf("email is invalid")
    }
    if strings.TrimSpace(r.Name) == "" {
        return fmt.Errorf("name is required")
    }
    return nil
}
```

В Go популярны `go-playground/validator`, но для простых случаев хватает ручной проверки. Не доверяйте валидации на клиенте: она только для UX.

### Единый формат ошибок

RFC 9457 (Problem Details for HTTP APIs) предлагает:

```json
{
  "type": "https://example.com/problems/validation-error",
  "title": "Validation failed",
  "status": 422,
  "detail": "email is invalid",
  "instance": "/users"
}
```

Минимально достаточно:

```json
{
  "error": {
    "code": "validation_error",
    "message": "email is invalid",
    "fields": {
      "email": "must contain @"
    }
  }
}
```

Правила:

- не отдавайте stack trace и внутренние SQL-ошибки;
- используйте стабильные машинночитаемые коды;
- возвращайте правильный HTTP-статус;
- логируйте внутренние ошибки с request ID, а клиенту давайте безопасное сообщение.

## 4.10. Частые ошибки

1. Изменяют состояние через `GET`.
2. Используют `POST` для всего.
3. Возвращают `200` с ошибкой в теле.
4. Путают `401` и `403`.
5. Не настраивают preflight для CORS.
6. Ставят `Access-Control-Allow-Origin: *` с credentials.
7. Хранят токены в `localStorage` без необходимости.
8. Не ставят `HttpOnly`/`Secure`/`SameSite` на сессионные cookie.
9. Версионируют API без стратегии deprecation.
10. Отдают `limit` без верхней границы.
11. Подставляют параметры сортировки в SQL.
12. Раскрывают внутренние ошибки клиенту.

## 4.11. Частые вопросы

1. Чем безопасный метод отличается от идемпотентного?
2. Почему `POST` не идемпотентен и как это исправить?
3. Чем `PUT` отличается от `PATCH`?
4. Когда возвращать `400`, `401`, `403`, `404`, `409`, `422`?
5. Что такое content negotiation?
6. Зачем нужен `Vary`?
7. Как работает CORS preflight?
8. Почему нельзя `*` вместе с credentials?
9. Зачем `HttpOnly`, `Secure`, `SameSite`?
10. Чем REST отличается от RPC и GraphQL?
11. Как версионировать API?
12. Чем cursor-пагинация лучше offset?
13. Как проектировать формат ошибок?

## 4.12. Источники

- RFC 9110. HTTP Semantics: <https://www.rfc-editor.org/rfc/rfc9110.html>
- MDN. HTTP: <https://developer.mozilla.org/ru/docs/Web/HTTP>
- MDN. CORS: <https://developer.mozilla.org/ru/docs/Web/HTTP/CORS>
- MDN. Set-Cookie: <https://developer.mozilla.org/ru/docs/Web/HTTP/Headers/Set-Cookie>
- RFC 9457. Problem Details for HTTP APIs: <https://www.rfc-editor.org/rfc/rfc9457.html>
- OWASP. CSRF Prevention Cheat Sheet: <https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html>
- GraphQL. Официальная документация: <https://graphql.org/learn/>
- Репозиторий курса: <https://github.com/MaxHayter/mipt-mts-golang-autumn-2026>
- Домашнее задание №4 (REST API, версионирование): <https://github.com/MaxHayter/mipt-mts-golang-autumn-2026/tree/master/homeworks/homework-04>
