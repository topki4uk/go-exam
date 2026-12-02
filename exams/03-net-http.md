# 3. Сеть и `net/http`

Пакет `net/http` — стандартная библиотека для HTTP-клиента и сервера. На собеседовании проверяют понимание `Handler`, middleware, таймаутов, работы с телом запроса и отмены через контекст.

## 3.1. Сервер

Минимальный сервер:

```go
package main

import (
    "fmt"
    "net/http"
)

func main() {
    http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
        fmt.Fprintln(w, "hello")
    })

    if err := http.ListenAndServe(":8080", nil); err != nil {
        panic(err)
    }
}
```

`http.ListenAndServe(addr, handler)`:

- создаёт `http.Server`;
- слушает TCP-адрес;
- для каждого соединения запускает горутину;
- передаёт запросы в `handler`;
- `nil` означает `http.DefaultServeMux`.

Для production лучше создавать `http.Server` явно, чтобы настроить таймауты.

```go
srv := &http.Server{
    Addr:              ":8080",
    Handler:           mux,
    ReadHeaderTimeout: 5 * time.Second,
    ReadTimeout:       15 * time.Second,
    WriteTimeout:      15 * time.Second,
    IdleTimeout:       60 * time.Second,
    MaxHeaderBytes:    1 << 20,
}

if err := srv.ListenAndServe(); err != nil && !errors.Is(err, http.ErrServerClosed) {
    log.Fatal(err)
}
```

### Таймауты сервера

| Поле | Что ограничивает |
|------|------------------|
| `ReadHeaderTimeout` | чтение заголовков запроса |
| `ReadTimeout` | чтение всего запроса, включая тело |
| `WriteTimeout` | запись ответа |
| `IdleTimeout` | время жизни keep-alive соединения без запросов |
| `MaxHeaderBytes` | максимальный размер заголовков |

Без таймаутов сервер уязвим к медленным клиентам (Slowloris): соединение может висеть почти бесконечно и занимать ресурсы.

## 3.2. `Handler`, `HandlerFunc`, `ServeMux`

### `Handler`

```go
type Handler interface {
    ServeHTTP(w ResponseWriter, r *Request)
}
```

Любой тип с методом `ServeHTTP` — обработчик.

### `HandlerFunc`

Адаптер, позволяющий использовать обычную функцию:

```go
type HandlerFunc func(w http.ResponseWriter, r *http.Request)

func (f HandlerFunc) ServeHTTP(w http.ResponseWriter, r *http.Request) {
    f(w, r)
}
```

```go
mux.Handle("/health", http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
    w.WriteHeader(http.StatusOK)
}))
```

### `ServeMux`

`ServeMux` сопоставляет URL с обработчиками. В Go 1.22+ поддерживаются методы и wildcard-параметры:

```go
mux := http.NewServeMux()

mux.HandleFunc("GET /users", listUsers)
mux.HandleFunc("POST /users", createUser)
mux.HandleFunc("GET /users/{id}", getUser)
mux.HandleFunc("PUT /users/{id}", updateUser)
mux.HandleFunc("DELETE /users/{id}", deleteUser)

func getUser(w http.ResponseWriter, r *http.Request) {
    id := r.PathValue("id")
    // ...
}
```

Правила:

- более специфичный паттерн выигрывает у более общего;
- `"/"` — корень и все пути, для которых нет более точного совпадения;
- `"/static/"` — поддерево;
- конфликтующие паттерны вызывают panic при регистрации;
- методы можно указывать в паттерне (`GET`, `POST`, ...).

До Go 1.22 маршрутизация была проще, и многие проекты использовали `chi`, `gorilla/mux` или `httprouter`. В новом коде для простых API часто хватает стандартного `ServeMux`.

## 3.3. Middleware

Middleware — функция, оборачивающая `http.Handler`.

```go
type Middleware func(http.Handler) http.Handler

func Chain(h http.Handler, mw ...Middleware) http.Handler {
    for i := len(mw) - 1; i >= 0; i-- {
        h = mw[i](h)
    }
    return h
}
```

Пример логирования:

```go
type statusRecorder struct {
    http.ResponseWriter
    status int
}

func (r *statusRecorder) WriteHeader(code int) {
    r.status = code
    r.ResponseWriter.WriteHeader(code)
}

func Logging(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        start := time.Now()
        rec := &statusRecorder{ResponseWriter: w, status: http.StatusOK}

        next.ServeHTTP(rec, r)

        log.Printf("%s %s %d %s", r.Method, r.URL.Path, rec.status, time.Since(start))
    })
}
```

Пример восстановления после panic:

```go
func Recovery(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        defer func() {
            if v := recover(); v != nil {
                log.Printf("panic: %v", v)
                http.Error(w, "internal server error", http.StatusInternalServerError)
            }
        }()
        next.ServeHTTP(w, r)
    })
}
```

Порядок важен: внешний middleware видит запрос раньше. Если logging снаружи recovery, он залогирует и панику, и ответ 500. Если наоборот — logging может не успеть зафиксировать статус.

Типичная цепочка:

```text
request → logging → rate limit → recovery → auth → handler
```

![Цепочка middleware](../images/middleware-chain.svg)

## 3.4. Клиент

### `http.Client`

```go
client := &http.Client{
    Timeout: 10 * time.Second,
    Transport: &http.Transport{
        MaxIdleConns:        100,
        MaxIdleConnsPerHost: 10,
        IdleConnTimeout:     90 * time.Second,
    },
}
```

`http.DefaultClient` не имеет таймаута. Использовать его в production опасно: запрос может висеть бесконечно. Всегда задавайте `Timeout` или используйте контекст с дедлайном.

### Запрос с контекстом

```go
req, err := http.NewRequestWithContext(ctx, http.MethodGet, url, nil)
if err != nil {
    return err
}
req.Header.Set("Accept", "application/json")

resp, err := client.Do(req)
if err != nil {
    return err
}
defer resp.Body.Close()
```

### Тело ответа

Тело нужно закрывать всегда, иначе соединение не вернётся в пул и будет утечка.

```go
defer resp.Body.Close()

body, err := io.ReadAll(io.LimitReader(resp.Body, 1<<20))
```

Чтобы переиспользовать keep-alive соединение, тело нужно дочитать до конца (или хотя бы до разумного предела). `Close` без чтения может привести к закрытию соединения.

### Редиректы

По умолчанию клиент следует до 10 редиректов. Поведение настраивается:

```go
client := &http.Client{
    CheckRedirect: func(req *http.Request, via []*http.Request) error {
        if len(via) >= 3 {
            return http.ErrUseLastResponse
        }
        return nil
    },
}
```

`http.ErrUseLastResponse` возвращает последний ответ без ошибки; другие ошибки прерывают цепочку.

### Cookies

```go
req.AddCookie(&http.Cookie{Name: "session", Value: "abc"})

for _, c := range resp.Cookies() {
    fmt.Println(c.Name, c.Value)
}
```

Для автоматического хранения cookies между запросами используйте `net/http/cookiejar`:

```go
jar, _ := cookiejar.New(nil)
client := &http.Client{Jar: jar, Timeout: 10 * time.Second}
```

## 3.5. `http.Request` и `http.Response`

### Request

Основные поля:

- `Method` — HTTP-метод;
- `URL` — разобранный URL;
- `Header` — заголовки;
- `Body` — тело (для сервера `io.ReadCloser`);
- `ContentLength`;
- `Host`;
- `RemoteAddr`;
- `Context()` — контекст запроса.

### Response

- `StatusCode`;
- `Status`;
- `Header`;
- `Body`;
- `ContentLength`;
- `TLS` — информация о TLS-соединении;
- `Request` — исходный запрос.

## 3.6. Отмена запроса через `context`

Когда клиент закрывает страницу, серверный `r.Context()` отменяется.

```go
func handler(w http.ResponseWriter, r *http.Request) {
    ctx := r.Context()

    result, err := slowOperation(ctx)
    if err != nil {
        if errors.Is(err, context.Canceled) {
            return // клиент ушёл, ответ писать некому
        }
        http.Error(w, err.Error(), http.StatusInternalServerError)
        return
    }

    json.NewEncoder(w).Encode(result)
}
```

Внутри `slowOperation` нужно проверять `ctx.Done()` и передавать контекст в БД/HTTP-клиент.

## 3.7. HTTP/1.1 и HTTP/2

### HTTP/1.1

- текстовый протокол;
- keep-alive по умолчанию: соединение переиспользуется для нескольких запросов;
- один запрос за раз на соединение (без pipelining, который почти не используется);
- заголовки передаются в открытом виде (если нет TLS).

### HTTP/2

- бинарный протокол;
- мультиплексирование: несколько потоков в одном TCP-соединении;
- сжатие заголовков (HPACK);
- приоритеты потоков;
- обычно работает только поверх TLS (ALPN `h2`);
- `h2c` (HTTP/2 без TLS) требует отдельной настройки, например `golang.org/x/net/http2`.

Go-сервер включает HTTP/2 автоматически при `ListenAndServeTLS`. Клиент тоже договаривается о HTTP/2 при TLS.

### Keep-alive

Keep-alive экономит TCP/TLS handshake. Минусы:

- соединение занимает ресурсы;
- при балансировке запросы могут «прилипать» к одному серверу;
- нужно правильно закрывать тело и настраивать `IdleConnTimeout`.

```go
transport := &http.Transport{
    DisableKeepAlives: false,
    MaxIdleConns:      100,
    IdleConnTimeout:   90 * time.Second,
}
```

### TLS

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

Всегда задавайте `MinVersion` не ниже TLS 1.2, а лучше 1.3, если клиенты поддерживают.

## 3.8. Статус-коды и ошибки

```go
w.Header().Set("Content-Type", "application/json")
w.WriteHeader(http.StatusCreated)
json.NewEncoder(w).Encode(user)
```

Популярные коды:

| Код | Значение |
|-----|----------|
| 200 | OK |
| 201 | Created |
| 204 | No Content |
| 301/302 | Redirect |
| 304 | Not Modified |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 405 | Method Not Allowed |
| 409 | Conflict |
| 422 | Unprocessable Entity |
| 429 | Too Many Requests |
| 500 | Internal Server Error |
| 502 | Bad Gateway |
| 503 | Service Unavailable |
| 504 | Gateway Timeout |

Важно: `WriteHeader` можно вызвать только один раз; повторный вызов игнорируется с предупреждением. Если вы начали писать тело, изменить статус уже нельзя.

`http.Error` удобен для текстовых ошибок, но для API лучше единый JSON-формат.

## 3.9. Ограничение размера тела и стриминг

### Ограничение размера

```go
func upload(w http.ResponseWriter, r *http.Request) {
    r.Body = http.MaxBytesReader(w, r.Body, 10<<20) // 10 MiB

    if err := r.ParseMultipartForm(10 << 20); err != nil {
        http.Error(w, "too large", http.StatusRequestEntityTooLarge)
        return
    }
}
```

`MaxBytesReader` не даёт прочитать больше лимита и возвращает ошибку. Это защита от переполнения памяти и DoS.

### Стриминг ответа

```go
func stream(w http.ResponseWriter, r *http.Request) {
    flusher, ok := w.(http.Flusher)
    if !ok {
        http.Error(w, "streaming unsupported", http.StatusInternalServerError)
        return
    }

    w.Header().Set("Content-Type", "text/event-stream")
    for i := 0; i < 10; i++ {
        fmt.Fprintf(w, "data: %d\n\n", i)
        flusher.Flush()

        select {
        case <-r.Context().Done():
            return
        case <-time.After(time.Second):
        }
    }
}
```

Стриминг полезен для SSE, больших файлов и логов. Помните, что при стриминге нельзя изменить статус после первого `Flush`.

### Отдача файлов

```go
http.ServeFile(w, r, "report.pdf")
// или
http.ServeContent(w, r, "report.pdf", modTime, file)
```

`ServeContent` умеет Range-запросы, кеширование и `If-Modified-Since`.

## 3.10. Graceful shutdown

Кратко (подробнее — в теме архитектуры):

```go
ctx, stop := signal.NotifyContext(context.Background(), syscall.SIGINT, syscall.SIGTERM)
defer stop()

go func() {
    if err := srv.ListenAndServe(); err != nil && !errors.Is(err, http.ErrServerClosed) {
        log.Fatal(err)
    }
}()

<-ctx.Done()

shutdownCtx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
defer cancel()

if err := srv.Shutdown(shutdownCtx); err != nil {
    log.Printf("shutdown: %v", err)
}
```

`Shutdown` перестаёт принимать новые соединения и ждёт завершения активных запросов до таймаута.

## 3.11. Частые ошибки

1. Используют `http.DefaultClient` без таймаута.
2. Забывают `defer resp.Body.Close()`.
3. Читают тело без ограничения размера.
4. Вызывают `WriteHeader` несколько раз.
5. Пишут в `ResponseWriter` после отмены контекста.
6. Не настраивают таймауты сервера.
7. Держат глобальный `http.Client` с изменяемым `Transport` без необходимости.
8. Игнорируют ошибку `json.Encode`.
9. Закрывают тело, не дочитав его, и удивляются, что keep-alive не работает.
10. Считают, что `r.Context()` отменяется только при shutdown сервера.

## 3.12. Частые вопросы

1. Чем `Handler` отличается от `HandlerFunc`?
2. Как работает `ServeMux` в Go 1.22+?
3. Что такое middleware и в каком порядке их применять?
4. Почему у `http.Client` должен быть таймаут?
5. Почему нужно закрывать тело ответа?
6. Как отменить запрос через контекст?
7. Чем HTTP/1.1 отличается от HTTP/2?
8. Что такое keep-alive и какие у него минусы?
9. Как ограничить размер тела запроса?
10. Как отдать поток данных клиенту?
11. Что делает `http.Server.Shutdown`?
12. Почему `WriteHeader` можно вызвать только один раз?

## 3.13. Источники

- Документация `net/http`: <https://pkg.go.dev/net/http>
- Go Blog. HTTP/2 Server Push: <https://go.dev/blog/h2push>
- Go Blog. Context: <https://go.dev/blog/context>
- MDN. HTTP: <https://developer.mozilla.org/ru/docs/Web/HTTP>
- RFC 9110 (HTTP Semantics): <https://www.rfc-editor.org/rfc/rfc9110.html>
- RFC 9113 (HTTP/2): <https://www.rfc-editor.org/rfc/rfc9113.html>
- Репозиторий курса, все лекции: <https://github.com/MaxHayter/mipt-mts-golang-autumn-2026/tree/master/lectures>
- Домашнее задание №4 (HTTP-сервер, middleware, graceful shutdown): <https://github.com/MaxHayter/mipt-mts-golang-autumn-2026/tree/master/homeworks/homework-04>
