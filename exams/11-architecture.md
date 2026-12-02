# 11. Паттерны и архитектура

Эта тема — про то, как раскладывать код по слоям и пакетам, чтобы его можно было менять и тестировать. На собеседовании важно не назвать как можно больше паттернов, а объяснить, какую проблему решает каждый слой и где проходит граница зависимостей.

## 11.1. SOLID

### S — Single Responsibility

У типа должна быть одна причина для изменения. В Go это часто «один пакет — одна зона ответственности».

Плохо: `UserService` одновременно ходит в БД, отправляет email, рендерит HTML и считает налоги. Хорошо: репозиторий, notifier, renderer, tax calculator — отдельно.

### O — Open/Closed

Код открыт для расширения, закрыт для изменения. В Go достигается интерфейсами и композицией, а не наследованием.

```go
type Notifier interface {
    Send(ctx context.Context, msg Message) error
}
```

Новый канал уведомлений — новый тип, а не правка `if channel == ...` в сервисе.

### L — Liskov Substitution

Реализация интерфейса должна соблюдать его контракт: не паниковать там, где ожидается ошибка, не возвращать бессмысленные значения, не нарушать инварианты.

В Go нет `extends`, но принцип применим к интерфейсам и встраиванию.

### I — Interface Segregation

Маленькие интерфейсы лучше больших. Потребитель должен зависеть только от того, что использует.

```go
type Reader interface { Read(p []byte) (int, error) }
type Writer interface { Write(p []byte) (int, error) }
```

`io.Reader`/`io.Writer` — эталон. Не делайте интерфейс на 20 методов «на будущее».

### D — Dependency Inversion

Высокоуровневая политика не должна зависеть от низкоуровневых деталей. Оба должны зависеть от абстракций.

В Go интерфейс объявляют там, где он **используется**, а реализацию передают снаружи.

```go
type UserRepository interface {
    Get(ctx context.Context, id int64) (*User, error)
    GetByEmail(ctx context.Context, email string) (*User, error)
    Save(ctx context.Context, u *User) error
}

type UserService struct {
    repo UserRepository
}

func NewUserService(repo UserRepository) *UserService {
    return &UserService{repo: repo}
}
```

`UserService` не знает, Postgres это, память или мок.

## 11.2. Чистая архитектура

Идея: код делится на слои, зависимости направлены **внутрь**, к домену. Домен не знает про HTTP, БД и фреймворки.

![Слои чистой архитектуры](../images/clean-architecture.svg)

Типичные слои:

1. **Entities / Domain** — бизнес-сущности и инварианты.
2. **Use cases / Application** — сценарии приложения.
3. **Interface adapters** — контроллеры, презентеры, репозитории, клиенты.
4. **Frameworks & drivers** — HTTP-сервер, БД, брокер, внешние API.

### Правило зависимостей

Стрелки зависимостей идут внутрь:

```text
HTTP → usecase → domain
Postgres → usecase → domain
```

Домен не импортирует `net/http`, `database/sql` или `encoding/json`. Usecase не знает, что данные хранятся в Postgres. Адаптеры знают про домен, но не наоборот.

### Порты и адаптеры

- **Порт** — интерфейс, который нужен домену/usecase.
- **Адаптер** — реализация порта: HTTP-контроллер, Postgres-репозиторий, Kafka-consumer.

```go
// Порт (в usecase/domain)
type UserRepository interface {
    Get(ctx context.Context, id int64) (*User, error)
}

// Адаптер (в infrastructure/postgres)
type pgUserRepo struct {
    db *sql.DB
}

func (r *pgUserRepo) Get(ctx context.Context, id int64) (*User, error) {
    // SQL здесь
}
```

### Что это даёт

- домен тестируется без БД и HTTP;
- можно заменить БД/транспорт;
- бизнес-правила не размазаны по handler'ам;
- зависимости явные.

### Чего избегать

- «слоёв ради слоёв»;
- DTO на каждый слой без необходимости;
- интерфейс на каждый тип;
- domain, который зависит от ORM-моделей;
- usecase, который знает про `http.Request`.

Для небольшого сервиса достаточно 3–4 пакетов. Чистая архитектура — инструмент, а не обязательный ритуал.

## 11.3. Реализация на Go

### Структура пакетов

```text
myapp/
├── cmd/
│   └── api/
│       └── main.go
├── internal/
│   ├── domain/
│   │   ├── user.go
│   │   └── errors.go
│   ├── usecase/
│   │   └── user.go
│   ├── adapter/
│   │   ├── http/
│   │   │   ├── user_handler.go
│   │   │   └── router.go
│   │   └── postgres/
│   │       └── user_repo.go
│   └── config/
│       └── config.go
├── migrations/
├── api/
│   └── openapi.yaml
├── deployments/
│   └── docker-compose.yml
├── Makefile
├── go.mod
└── go.sum
```

### `cmd`

Точки входа. В `main.go` — сборка зависимостей и запуск, без бизнес-логики.

```go
func main() {
    cfg := config.MustLoad()

    db := mustDB(cfg.DatabaseURL)
    defer db.Close()

    repo := postgres.NewUserRepo(db)
    svc := usecase.NewUserService(repo)
    handler := httpadapter.NewUserHandler(svc)

    srv := &http.Server{
        Addr:    cfg.HTTPAddr,
        Handler: httpadapter.NewRouter(handler),
    }

    // graceful shutdown...
}
```

### `internal`

Пакеты внутри `internal` может импортировать только код из родительской директории. Это ограничение компилятора, а не соглашение. Хорошо подходит для приложения, которое не является библиотекой.

### `pkg`

Неофициальная договорённость: код, который могут импортировать другие проекты. Не нужно складывать туда всё подряд. Если проект — приложение, `pkg` может вообще не быть.

### `api`, `migrations`, `deployments`

- `api` — OpenAPI/protobuf-контракты;
- `migrations` — SQL-миграции;
- `deployments` — Dockerfile, compose, k8s-манифесты;
- `configs` — примеры конфигов (без секретов).

### DI

В Go dependency injection обычно делают вручную через конструкторы.

```go
repo := postgres.NewUserRepo(db)
svc := usecase.NewUserService(repo, logger)
handler := httpadapter.NewUserHandler(svc)
```

Плюсы: явно, без магии, легко читать. Минусы: много boilerplate в больших проектах.

Инструменты:

- `google/wire` — генерация кода для DI;
- `uber-go/fx` — runtime DI и lifecycle;
- `samber/do` — лёгкий контейнер.

Начинать стоит с ручной сборки. Контейнеры оправданы, когда граф зависимостей большой.

## 11.4. Паттерны

### Repository

Инкапсулирует доступ к данным за интерфейсом.

```go
type UserRepository interface {
    Get(ctx context.Context, id int64) (*User, error)
    Save(ctx context.Context, u *User) error
    Delete(ctx context.Context, id int64) error
}
```

Плюсы: usecase не знает SQL, легко подменить в тестах. Минусы: «протекающие» абстракции, сложные запросы плохо ложатся в CRUD-интерфейс.

### Service

Содержит бизнес-сценарии, координирует репозитории и внешние сервисы.

```go
type UserService struct {
    repo  UserRepository
    tokens TokenIssuer
}

func (s *UserService) Register(ctx context.Context, email, password string) (*User, error) {
    if _, err := s.repo.GetByEmail(ctx, email); err == nil {
        return nil, ErrEmailTaken
    }
    // hash password, save user, issue token
}
```

### Adapter

Преобразует интерфейс одной системы в интерфейс другой: HTTP-запрос → вызов usecase, SQL-строка → доменная сущность.

### Factory

Функция/тип, создающий объект с валидацией и настройкой.

```go
func NewUser(email, name string) (*User, error) {
    if !strings.Contains(email, "@") {
        return nil, ErrInvalidEmail
    }
    return &User{Email: email, Name: name}, nil
}
```

В Go фабрика — это обычно `New...`, а не отдельный класс.

### Decorator

Оборачивает поведение, добавляя функциональность.

```go
type LoggingRepo struct {
    next UserRepository
    log  *slog.Logger
}

func (r *LoggingRepo) Get(ctx context.Context, id int64) (*User, error) {
    r.log.Info("get user", "id", id)
    return r.next.Get(ctx, id)
}
```

Middleware — частный случай декоратора.

### Strategy

Выбор алгоритма через интерфейс.

```go
type PaymentProvider interface {
    Charge(ctx context.Context, amount Money) error
}

type Checkout struct {
    provider PaymentProvider
}
```

## 11.5. Монолит vs микросервисы

| Критерий | Монолит | Микросервисы |
|----------|---------|--------------|
| Деплой | один артефакт | много независимых |
| Связность | высокая внутри | слабая между сервисами |
| Транзакции | локальные ACID | saga/outbox/eventual consistency |
| Масштабирование | целиком | по сервисам |
| Отладка | проще | сложнее, нужна трассировка |
| Команда | одна | несколько |
| Инфраструктура | проще | Kubernetes, брокеры, observability |
| Стоимость | ниже на старте | выше |

Микросервисы имеют смысл, когда:

- несколько команд мешают друг другу в одном репозитории;
- разные части нагрузки нужно масштабировать независимо;
- есть чёткие bounded contexts;
- инфраструктура и культура готовы.

Не стоит начинать с микросервисов «на вырост». Модульный монолит с чёткими границами часто лучший старт.

## 11.6. DDD обзорно

DDD (Domain-Driven Design) — подход к моделированию сложной предметной области.

- **Ubiquitous language** — единый язык бизнеса и кода.
- **Bounded context** — граница, внутри которой модель имеет конкретный смысл.
- **Entity** — объект с идентичностью.
- **Value object** — неизменяемый объект без идентичности (`Money`, `Email`).
- **Aggregate** — кластер сущностей с корнем и инвариантами.
- **Domain event** — факт, произошедший в домене.
- **Repository** — доступ к агрегатам.
- **Anti-corruption layer** — изоляция от чужой модели.

В Go DDD выражается типами, пакетами и интерфейсами, а не «DDD-фреймворком». Не тащите CQRS/Event Sourcing без реальной потребности.

## 11.7. Docker Compose

Compose описывает локальный стек сервисов.

```yaml
services:
  app:
    build: .
    ports:
      - "8080:8080"
    environment:
      DATABASE_URL: postgres://app:secret@postgres:5432/app?sslmode=disable
      REDIS_ADDR: redis:6379
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_started
    networks:
      - backend

  postgres:
    image: postgres:17
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: secret
      POSTGRES_DB: app
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d app"]
      interval: 5s
      timeout: 3s
      retries: 5
    networks:
      - backend

  redis:
    image: redis:7-alpine
    networks:
      - backend

volumes:
  pgdata:

networks:
  backend:
```

Ключевые понятия:

- **services** — контейнеры;
- **networks** — изоляция и DNS-имена (сервис доступен по имени);
- **volumes** — постоянное хранение (данные БД);
- **depends_on + healthcheck** — порядок запуска;
- **environment** — конфигурация, секреты лучше через `.env`/secret manager.

`docker compose up -d --wait` поднимает стек и ждёт healthcheck. `docker compose down` останавливает; `-v` удаляет volumes.

## 11.8. Graceful shutdown

Приложение должно корректно завершаться по `SIGTERM`/`SIGINT`:

1. Перестать принимать новые запросы.
2. Дождаться активных запросов.
3. Остановить фоновые задачи.
4. Закрыть БД, брокер, flush-буферы.
5. Выйти с кодом 0.

```go
func main() {
    ctx, stop := signal.NotifyContext(context.Background(), syscall.SIGINT, syscall.SIGTERM)
    defer stop()

    srv := &http.Server{Addr: ":8080", Handler: mux}
    go func() {
        if err := srv.ListenAndServe(); err != nil && !errors.Is(err, http.ErrServerClosed) {
            log.Printf("listen: %v", err)
        }
    }()

    <-ctx.Done()
    log.Println("shutting down...")

    shutdownCtx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
    defer cancel()

    if err := srv.Shutdown(shutdownCtx); err != nil {
        log.Printf("http shutdown: %v", err)
    }

    // остановить фоновые воркеры
    // дождаться wg.Wait()
    // закрыть БД/брокер
    log.Println("bye")
}
```

Важно:

- `os.Exit` пропускает `defer` — не используйте его в середине shutdown;
- `Shutdown` не ждёт hijacked-соединений (WebSocket) — их нужно закрывать отдельно;
- фоновые воркеры должны слушать `ctx.Done()`;
- таймаут shutdown должен быть меньше, чем время, которое даёт orchestrator (например, Kubernetes `terminationGracePeriodSeconds`).

## 11.9. Makefile

Makefile автоматизирует повторяющиеся команды.

```makefile
.PHONY: build test test-race lint run cover

APP ?= app
GO ?= go

build:
	$(GO) build -o bin/$(APP) ./cmd/$(APP)

test:
	$(GO) test ./...

test-race:
	$(GO) test -race -count=1 ./...

lint:
	golangci-lint run ./...

run:
	$(GO) run ./cmd/$(APP)

cover:
	$(GO) test -coverprofile=coverage.out ./...
	$(GO) tool cover -html=coverage.out
```

Правила:

- `.PHONY` для целей, которые не создают файлы;
- отступы — **табы**, не пробелы;
- переменные для команд/параметров;
- не хранить секреты в Makefile;
- цели должны быть простыми и предсказуемыми.

## 11.10. Частые вопросы

1. Что такое инверсия зависимостей?
2. Как SOLID применяется в Go, где нет наследования?
3. Какие слои есть в чистой архитектуре?
4. Куда направлены зависимости?
5. Где объявлять интерфейсы?
6. Зачем `internal`?
7. Чем `pkg` отличается от `internal`?
8. Как делать DI в Go?
9. Чем монолит отличается от микросервисов?
10. Что такое bounded context?
11. Зачем Docker Compose?
12. Как реализовать graceful shutdown?
13. Зачем Makefile?

## 11.11. Источники

- Robert C. Martin. Clean Architecture (книга)
- Alistair Cockburn. Hexagonal Architecture: <https://alistair.cockburn.us/hexagonal-architecture/>
- Go Blog. Organizing a Go module: <https://go.dev/doc/modules/layout>
- Go Blog. Package names: <https://go.dev/blog/package-names>
- Go Wiki. Code Review Comments: <https://go.dev/wiki/CodeReviewComments>
- `google/wire`: <https://github.com/google/wire>
- `uber-go/fx`: <https://github.com/uber-go/fx>
- Docker Compose. Документация: <https://docs.docker.com/compose/>
- Kubernetes. Pod lifecycle: <https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/>
- GNU Make. Документация: <https://www.gnu.org/software/make/manual/make.html>
- Репозиторий курса: <https://github.com/MaxHayter/mipt-mts-golang-autumn-2026>
