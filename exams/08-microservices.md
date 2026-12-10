# 8. Микросервисы: RPC, gRPC, OpenAPI

Микросервисы общаются синхронно (запрос-ответ) или асинхронно (события/сообщения). На собеседовании обычно просят сравнить REST, RPC и gRPC, объяснить protobuf, контракты, service discovery, retries и circuit breaker.

## 8.1. Синхронное и асинхронное взаимодействие

### Синхронное

Клиент отправляет запрос и ждёт ответ.

```text
order-service ──HTTP──> payment-service
       <──ответ──────
```

Плюсы:

- просто понять и отладить;
- сразу известен результат;
- удобно для пользовательских запросов.

Минусы:

- связность по времени: если downstream недоступен, запрос падает/ждёт;
- каскадные отказы;
- задержка складывается по цепочке;
- нужны таймауты, retries, circuit breaker.

### Асинхронное

Сервис публикует событие и не ждёт обработки.

```text
order-service ──event──> broker ──> payment-service
```

Плюсы:

- развязка;
- буферизация пиков;
- устойчивость к временной недоступности consumer'а;
- легко добавить нового подписчика.

Минусы:

- eventual consistency;
- сложнее отладка и трассировка;
- дубликаты и порядок;
- нужна идемпотентность;
- сложнее понять «завершилось ли».

На практике часто комбинируют: синхронно — для пользовательского ответа, асинхронно — для побочных эффектов (письма, аналитика, интеграции).

## 8.2. REST, RPC, gRPC

| Критерий | REST | RPC/gRPC |
|----------|------|----------|
| Стиль | ресурсы + HTTP-методы | вызов процедур |
| Формат | JSON/XML | protobuf (обычно) |
| Транспорт | HTTP/1.1 или HTTP/2 | HTTP/2 |
| Контракт | OpenAPI | `.proto` |
| Кодогенерация | возможна | встроена |
| Стриминг | ограничен | есть все виды |
| Браузер | нативно | нужен grpc-web/Connect |
| Кеширование | хорошо | ограничено |
| Отладка | curl/JSON | нужны инструменты |

### Когда REST

- публичное API;
- простая CRUD-модель;
- важны кеширование и HTTP-семантика;
- клиенты — браузеры/мобильные приложения.

### Когда gRPC

- внутренние сервисы;
- высокая нагрузка и низкая задержка;
- строгий контракт и кодогенерация;
- стриминг;
- polyglot-среда.

### Когда RPC без gRPC

- простые внутренние вызовы;
- нет инфраструктуры для HTTP/2;
- нужна совместимость со старыми системами.

## 8.3. Protocol Buffers

Protobuf — бинарный формат сериализации и язык описания контрактов.

```proto
syntax = "proto3";

package user.v1;

option go_package = "example.com/api/user/v1;userv1";

message User {
  int64 id = 1;
  string name = 2;
  string email = 3;
}

message GetUserRequest {
  int64 id = 1;
}

service UserService {
  rpc GetUser(GetUserRequest) returns (User);
  rpc ListUsers(ListUsersRequest) returns (stream User);
}
```

### Правила совместимости

- номер поля — часть контракта, его нельзя менять;
- удалённые номера нужно помечать `reserved`, чтобы не переиспользовать;
- нельзя менять тип поля на несовместимый;
- новые поля добавляйте с новыми номерами;
- `optional` в proto3 позволяет отличать «не задано» от нулевого значения;
- `oneof` для взаимоисключающих полей;
- переименование поля безопасно для бинарного формата, но ломает JSON-имена и код.

```proto
message User {
  reserved 4, 7;
  reserved "old_field";
}
```

### Генерация

```bash
protoc --go_out=. --go-grpc_out=. user.proto
```

Современный вариант — `buf`:

```bash
buf generate
```

Генерируются структуры сообщений, клиент и сервер. Руками править сгенерированный код нельзя.

## 8.4. gRPC

gRPC — RPC-фреймворк поверх HTTP/2 с protobuf.

### Виды методов

| Вид | Клиент | Сервер |
|-----|--------|--------|
| Unary | один запрос | один ответ |
| Server streaming | один запрос | поток ответов |
| Client streaming | поток запросов | один ответ |
| Bidirectional | поток запросов | поток ответов |

```proto
service Chat {
  rpc Send(Message) returns (Message);                 // unary
  rpc Subscribe(Empty) returns (stream Message);       // server streaming
  rpc Upload(stream Chunk) returns (UploadResult);     // client streaming
  rpc Chat(stream Message) returns (stream Message);   // bidi
}
```

### Сервер

```go
type userServer struct {
    userv1.UnimplementedUserServiceServer
}

func (s *userServer) GetUser(ctx context.Context, req *userv1.GetUserRequest) (*userv1.User, error) {
    u, err := s.repo.Get(ctx, req.GetId())
    if err != nil {
        return nil, status.Errorf(codes.NotFound, "user %d not found", req.GetId())
    }
    return &userv1.User{Id: u.ID, Name: u.Name, Email: u.Email}, nil
}

func main() {
    lis, err := net.Listen("tcp", ":50051")
    if err != nil {
        log.Fatal(err)
    }

    s := grpc.NewServer()
    userv1.RegisterUserServiceServer(s, &userServer{})
    log.Fatal(s.Serve(lis))
}
```

### Клиент

```go
conn, err := grpc.NewClient("localhost:50051", grpc.WithTransportCredentials(insecure.NewCredentials()))
if err != nil {
    return err
}
defer conn.Close()

client := userv1.NewUserServiceClient(conn)

ctx, cancel := context.WithTimeout(context.Background(), 2*time.Second)
defer cancel()

u, err := client.GetUser(ctx, &userv1.GetUserRequest{Id: 42})
if err != nil {
    st, ok := status.FromError(err)
    if ok && st.Code() == codes.NotFound {
        // ...
    }
    return err
}
```

### Дедлайны

gRPC передаёт дедлайн через заголовки. Если сервер не успевает, клиент получает `DeadlineExceeded`. Дедлайн нужно пробрасывать в БД и downstream-вызовы.

```go
ctx, cancel := context.WithTimeout(ctx, 500*time.Millisecond)
defer cancel()
```

### Метаданные

```go
md := metadata.Pairs("x-request-id", reqID)
ctx := metadata.NewOutgoingContext(ctx, md)
```

На сервере:

```go
md, ok := metadata.FromIncomingContext(ctx)
```

Для авторизации обычно используют `authorization: Bearer ...` в metadata.

### Интерсепторы

Аналог middleware:

```go
func loggingInterceptor(
    ctx context.Context,
    req any,
    info *grpc.UnaryServerInfo,
    handler grpc.UnaryHandler,
) (any, error) {
    start := time.Now()
    resp, err := handler(ctx, req)
    log.Printf("%s %s %v", info.FullMethod, time.Since(start), err)
    return resp, err
}

s := grpc.NewServer(grpc.UnaryInterceptor(loggingInterceptor))
```

Интерсепторы нужны для логирования, метрик, трейсинга, авторизации, recovery.

### Ошибки

gRPC использует коды:

- `OK`, `Canceled`, `Unknown`;
- `InvalidArgument`, `NotFound`, `AlreadyExists`;
- `PermissionDenied`, `Unauthenticated`;
- `ResourceExhausted`, `FailedPrecondition`;
- `Unavailable`, `DeadlineExceeded`, `Internal`.

```go
return nil, status.Error(codes.InvalidArgument, "id must be positive")
```

Не возвращайте обычные `errors.New` через gRPC: клиент получит `Unknown`.

### gRPC и браузер

Браузер не умеет полноценный gRPC. Варианты:

- grpc-web (прокси);
- Connect (совместим с gRPC/HTTP+JSON);
- REST gateway (grpc-gateway).

## 8.5. OpenAPI и Swagger

OpenAPI — спецификация HTTP API в YAML/JSON. Swagger — историческое название инструментов вокруг неё.

```yaml
openapi: 3.1.0
info:
  title: User API
  version: 1.0.0
paths:
  /users/{id}:
    get:
      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: integer
      responses:
        "200":
          description: OK
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/User"
components:
  schemas:
    User:
      type: object
      required: [id, name]
      properties:
        id:
          type: integer
        name:
          type: string
```

### Contract-first vs code-first

- **Contract-first**: сначала спецификация, потом генерация серверов/клиентов. Хорошо для параллельной работы и внешних партнёров.
- **Code-first**: сначала код, спецификация генерируется (например, `swag` по комментариям). Быстрее стартовать, но спецификация может отставать.

### Генерация

- `oapi-codegen` — типы, сервер, клиент для Go;
- `openapi-generator` — много языков;
- `swag` — Swagger из комментариев Go;
- Swagger UI — интерактивная документация.

```bash
oapi-codegen -generate types,server -package api openapi.yaml > api.gen.go
```

Правила:

- спецификация — источник истины;
- сгенерированный код не правится руками;
- контракт версионируется вместе с кодом;
- в CI проверяйте, что спецификация валидна и не ломает совместимость.

## 8.6. Service discovery и load balancing

### Service discovery

В динамической среде инстансы появляются и исчезают. Клиенту нужно знать актуальные адреса.

- **Client-side discovery**: клиент спрашивает реестр (Consul, etcd, Eureka) и сам выбирает инстанс.
- **Server-side discovery**: клиент идёт на балансировщик/Service, тот выбирает инстанс.
- **Kubernetes**: `Service` даёт стабильный DNS-адрес и балансировку; headless-сервис отдаёт адреса подов.

Health checks важны: реестр должен убирать мёртвые инстансы.

### Алгоритмы балансировки

- round-robin;
- least connections;
- least response time;
- random;
- consistent hashing (для кешей/шардирования);
- weighted (по мощности инстансов).

### Retries

Повторять можно только **идемпотентные** операции. Иначе повтор создаст дубликат.

```go
for attempt := 0; attempt < 3; attempt++ {
    err := call(ctx)
    if err == nil {
        return nil
    }
    if !isRetryable(err) {
        return err
    }

    delay := time.Duration(1<<attempt) * 100 * time.Millisecond
    delay += time.Duration(rand.Int63n(int64(delay / 2))) // jitter

    select {
    case <-time.After(delay):
    case <-ctx.Done():
        return ctx.Err()
    }
}
```

Правила:

- exponential backoff + jitter;
- ограниченное число попыток;
- retry budget, чтобы не устроить retry storm;
- не повторять `400`, `401`, `403`, `404`, `422`;
- повторять `429`, `502`, `503`, `504`, сетевые ошибки;
- учитывать `Retry-After`.

### Circuit breaker

Предохранитель размыкает цепь, если downstream стабильно падает, чтобы не добивать его и не ждать таймаутов.

Состояния:

- **Closed** — запросы идут, ошибки считаются;
- **Open** — запросы сразу отклоняются (fail fast);
- **Half-open** — пропускается пробный запрос; успех → Closed, ошибка → Open.

```text
        ошибок больше порога
Closed ─────────────────────> Open
   ^                             │
   │ успех                       │ таймаут
   └──────── Half-open <─────────┘
```

Библиотеки: `sony/gobreaker`, `afex/hystrix-go`, `failsafe-go`.

### Таймауты и бюджет

- у каждого вызова должен быть таймаут;
- дедлайн нужно пробрасывать downstream;
- общий бюджет запроса не должен превышать SLA;
- таймаут не должен быть больше, чем у вызывающего.

### Bulkhead

Изоляция ресурсов: отдельные пулы соединений/воркеров для разных downstream, чтобы падение одного не забирало все ресурсы.

## 8.7. Контракты и версионирование

Контракт — это API, который нельзя ломать без предупреждения.

Правила:

- добавлять поля можно, удалять — через deprecation;
- не менять смысл полей;
- не переиспользовать номера в protobuf;
- не менять тип в JSON без версии;
- ошибки и коды — часть контракта;
- контрактные тесты (consumer-driven contracts) помогают заметить поломки.

Инструменты: `buf breaking` для protobuf, `oasdiff` для OpenAPI, Pact для consumer-driven contracts.

## 8.8. Оркестрация vs хореография

### Оркестрация

Есть центральный координатор, который знает шаги.

```text
order-orchestrator
  → reserve stock
  → charge payment
  → ship order
  → on failure: compensate
```

Плюсы: явный сценарий, проще отладка, контроль таймаутов. Минусы: координатор знает много о других сервисах, риск «умного» центрального сервиса.

### Хореография

Сервисы слушают события и реагируют.

```text
OrderCreated → inventory reserves → InventoryReserved → payment charges
```

Плюсы: слабая связность, легко добавить участника. Минусы: сложнее понять общий поток, циклические события, дубликаты, отладка.

На практике: оркестрация — для сложных бизнес-процессов с явными шагами; хореография — для простых реакций и интеграций.

## 8.9. Частые вопросы

1. Чем синхронное взаимодействие отличается от асинхронного?
2. Когда выбрать REST, а когда gRPC?
3. Зачем protobuf и какие у него правила совместимости?
4. Какие виды стриминга есть в gRPC?
5. Как передать дедлайн и метаданные в gRPC?
6. Чем gRPC-коды отличаются от HTTP-кодов?
7. Что такое OpenAPI и contract-first?
8. Как работает service discovery?
9. Какие алгоритмы балансировки бывают?
10. Когда можно делать retry?
11. Как работает circuit breaker?
12. Чем оркестрация отличается от хореографии?

## 8.10. Источники

- gRPC. Core concepts: <https://grpc.io/docs/what-is-grpc/core-concepts/>
- gRPC. Go quick start: <https://grpc.io/docs/languages/go/quickstart/>
- Protocol Buffers. Language guide: <https://protobuf.dev/programming-guides/proto3/>
- Protocol Buffers. Best practices: <https://protobuf.dev/programming-guides/dos-donts/>
- OpenAPI Specification: <https://spec.openapis.org/oas/latest.html>
- `oapi-codegen`: <https://github.com/oapi-codegen/oapi-codegen>
- `buf`: <https://buf.build/docs/>
- Microsoft. Circuit Breaker pattern: <https://learn.microsoft.com/en-us/azure/architecture/patterns/circuit-breaker>
- Microsoft. Retry pattern: <https://learn.microsoft.com/en-us/azure/architecture/patterns/retry>
- Microservices.io: <https://microservices.io/patterns/index.html>
- Репозиторий курса, лекция 10 (RPC, protobuf, gRPC, streaming, interceptors): <https://github.com/MaxHayter/mipt-mts-golang-autumn-2026/tree/master/lectures/lecture-10>
- Лекция 10, gRPC-пример: <https://github.com/MaxHayter/mipt-mts-golang-autumn-2026/tree/master/lectures/lecture-10/05-grpc>
- Репозиторий курса: <https://github.com/MaxHayter/mipt-mts-golang-autumn-2026>
