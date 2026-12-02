# 10. Тестирование

Тестирование в Go встроено в язык и инструменты: `go test`, табличные тесты, бенчмарки, фаззинг, `httptest`, `-race`. На собеседовании проверяют не только API, но и умение выбрать уровень теста и не превратить тесты в хрупкую декорацию.

## 10.1. Пирамида тестирования

```text
        /\
       /e2e\        мало, дорого, медленно
      /------\
     /интегр.\     средне
    /----------\
   /   unit     \  много, дешево, быстро
  /--------------\
```

- **Unit** — проверяют одну функцию/компонент в изоляции. Быстрые, детерминированные.
- **Integration** — проверяют взаимодействие с БД, HTTP, брокером, файлами.
- **E2E** — проверяют сценарий целиком через реальные интерфейсы.
- **Contract** — проверяют совместимость контрактов между сервисами.

Пирамида — ориентир, а не догма. В микросервисах иногда больше интеграционных и контрактных тестов, чем unit.

## 10.2. Unit-тесты

### Базовый тест

```go
func Add(a, b int) int { return a + b }
```

```go
func TestAdd(t *testing.T) {
    got := Add(2, 3)
    if got != 5 {
        t.Fatalf("Add(2, 3) = %d, want 5", got)
    }
}
```

Запуск:

```bash
go test ./...
go test -v ./...
go test -run TestAdd ./...
```

### Table-driven tests

Стандарт для Go: один тест, много кейсов.

```go
func TestEvalPostfix(t *testing.T) {
    tests := []struct {
        name    string
        tokens  []string
        want    int
        wantErr bool
    }{
        {
            name:   "simple addition",
            tokens: []string{"2", "3", "+"},
            want:   5,
        },
        {
            name:    "division by zero",
            tokens:  []string{"1", "0", "/"},
            wantErr: true,
        },
        {
            name:    "broken expression",
            tokens:  []string{"1", "+"},
            wantErr: true,
        },
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            got, err := EvalPostfix(tt.tokens)

            if tt.wantErr {
                if err == nil {
                    t.Fatalf("expected error, got nil")
                }
                return
            }

            if err != nil {
                t.Fatalf("unexpected error: %v", err)
            }
            if got != tt.want {
                t.Errorf("got %d, want %d", got, tt.want)
            }
        })
    }
}
```

Плюсы:

- кейсы легко добавлять;
- видно покрытие сценариев;
- `t.Run` даёт изолированный вывод и возможность `-run`.

### `t.Helper`

```go
func assertNoError(t *testing.T, err error) {
    t.Helper()
    if err != nil {
        t.Fatalf("unexpected error: %v", err)
    }
}
```

Без `t.Helper()` ошибка будет указывать на строку внутри хелпера, а не на место вызова.

### `t.Cleanup`

```go
func TestWithTempFile(t *testing.T) {
    f, err := os.CreateTemp(t.TempDir(), "test-*")
    if err != nil {
        t.Fatal(err)
    }
    t.Cleanup(func() {
        f.Close()
    })
    // ...
}
```

`t.TempDir()` создаёт директорию и удаляет её после теста. `t.Cleanup` выполняются в обратном порядке, как `defer`.

### Параллельные тесты

```go
func TestParallel(t *testing.T) {
    tests := []struct{
        name string
        in   int
    }{
        {"one", 1},
        {"two", 2},
    }

    for _, tt := range tests {
        tt := tt // до Go 1.22; в новых версиях не обязательно
        t.Run(tt.name, func(t *testing.T) {
            t.Parallel()
            // ...
        })
    }
}
```

Параллельные тесты ускоряют прогон, но требуют независимости: не делить глобальное состояние, не использовать общие файлы без уникальных имён.

### `-short`

```go
if testing.Short() {
    t.Skip("skipping integration test in short mode")
}
```

```bash
go test -short ./...
```

Удобно отделять быстрые unit-тесты от тяжёлых интеграционных.

## 10.3. Моки

### Через интерфейсы

В Go моки естественно делать через интерфейсы: потребитель объявляет нужное поведение, тест подставляет фейк.

```go
type UserRepo interface {
    Get(ctx context.Context, id int64) (*User, error)
}

type fakeRepo struct {
    users map[int64]*User
}

func (f *fakeRepo) Get(ctx context.Context, id int64) (*User, error) {
    u, ok := f.users[id]
    if !ok {
        return nil, ErrNotFound
    }
    return u, nil
}
```

Плюс: нет внешних зависимостей, тест быстрый и явный.

### Генерация моков

- `mockgen` (go.uber.org/mock);
- `moq`;
- `counterfeiter`;
- `testify/mock`.

```go
//go:generate mockgen -source=repo.go -destination=mocks/repo_mock.go -package=mocks
```

### Когда моки вредны

- мок повторяет реализацию и ломается при любом рефакторинге;
- мокают всё, включая stdlib;
- тест проверяет вызовы, а не поведение;
- мок скрывает проблему интеграции.

Правило: мокайте границы (внешние сервисы, время, случайность), а не внутренние детали.

### Время и случайность

```go
type Clock interface {
    Now() time.Time
}

type realClock struct{}
func (realClock) Now() time.Time { return time.Now() }

type fakeClock struct{ t time.Time }
func (f fakeClock) Now() time.Time { return f.t }
```

Для случайности передавайте `io.Reader`/функцию, а не вызывайте `rand` напрямую.

## 10.4. HTTP-тесты

### `httptest.NewRecorder`

```go
func TestHandler(t *testing.T) {
    req := httptest.NewRequest(http.MethodGet, "/users/42", nil)
    rec := httptest.NewRecorder()

    handler := http.HandlerFunc(getUser)
    handler.ServeHTTP(rec, req)

    if rec.Code != http.StatusOK {
        t.Fatalf("status = %d, want 200", rec.Code)
    }

    var u User
    if err := json.NewDecoder(rec.Body).Decode(&u); err != nil {
        t.Fatal(err)
    }
    if u.ID != 42 {
        t.Errorf("id = %d, want 42", u.ID)
    }
}
```

`httptest.NewRequest` создаёт запрос без сети, `NewRecorder` — `ResponseWriter` в памяти.

### `httptest.NewServer`

```go
func TestClient(t *testing.T) {
    srv := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        w.Header().Set("Content-Type", "application/json")
        json.NewEncoder(w).Encode(User{ID: 42, Name: "Ada"})
    }))
    defer srv.Close()

    client := &http.Client{Timeout: time.Second}
    resp, err := client.Get(srv.URL + "/users/42")
    if err != nil {
        t.Fatal(err)
    }
    defer resp.Body.Close()
    // ...
}
```

`NewServer` поднимает реальный HTTP-сервер на localhost — удобно для тестирования клиентов, middleware и таймаутов.

## 10.5. Интеграционные тесты

### БД

Варианты:

1. Реальная БД в Docker (testcontainers, docker compose).
2. Отдельная схема на тест.
3. Транзакция с rollback после теста.
4. `sqlmock` — только для unit-тестов SQL-слоя, не заменяет интеграцию.

Пример с testcontainers-go:

```go
func TestRepo(t *testing.T) {
    ctx := context.Background()

    pg, err := postgres.Run(ctx, "postgres:17",
        postgres.WithDatabase("test"),
        postgres.WithUsername("test"),
        postgres.WithPassword("test"),
        testcontainers.WithWaitStrategy(
            wait.ForLog("database system is ready to accept connections").
                WithOccurrence(2).WithStartupTimeout(30*time.Second),
        ),
    )
    if err != nil {
        t.Fatal(err)
    }
    t.Cleanup(func() {
        if err := pg.Terminate(ctx); err != nil {
            t.Errorf("terminate: %v", err)
        }
    })

    dsn, err := pg.ConnectionString(ctx, "sslmode=disable")
    if err != nil {
        t.Fatal(err)
    }

    db, err := sql.Open("pgx", dsn)
    if err != nil {
        t.Fatal(err)
    }
    t.Cleanup(func() { db.Close() })

    // миграции и тесты
}
```

Плюсы: настоящий Postgres, настоящие типы, настоящие блокировки. Минусы: Docker, время запуска, флаки.

### Теги сборки

```go
//go:build integration

package repo_test
```

```bash
go test -tags=integration ./...
```

Так интеграционные тесты не мешают быстрым unit-прогонам.

### Внешние HTTP-сервисы

- `httptest.NewServer` с фейком;
- `gock`/`httpmock`;
- контрактные тесты;
- реальный sandbox — только для e2e.

## 10.6. E2E и contract testing

### Функциональные тесты

Проверяют бизнес-сценарий через публичный интерфейс приложения (HTTP API, CLI, gRPC), но без полного production-окружения. Например, поднимают приложение с тестовой БД и проверяют цепочку «создать заказ → получить его → оплатить». Это промежуточный уровень между интеграционными и e2e.

### E2E

Проверяет сценарий через реальные интерфейсы: HTTP, БД, брокер, иногда UI.

Плюсы: максимальная уверенность. Минусы: медленно, дорого, хрупко. E2E стоит держать немного и запускать в CI/перед релизом.

### Contract testing

Проверяет, что consumer и provider понимают контракт одинаково.

- **Consumer-driven contracts** (Pact): consumer описывает ожидания, provider проверяет.
- **Схемные проверки**: OpenAPI/protobuf compatibility.
- **Buf breaking**: ломающие изменения protobuf.
- **Schemathesis** и подобные инструменты для property-based проверки API.

Contract-тесты дешевле e2e и ловят несовместимость раньше.

## 10.7. Покрытие

```bash
go test -cover ./...
go test -coverprofile=coverage.out ./...
go tool cover -html=coverage.out
```

Важно:

- 100% покрытие не означает отсутствие багов;
- покрытие полезно как индикатор непротестированных веток;
- не пишите бессмысленные тесты ради процента;
- для критичных пакетов можно требовать порог в CI.

## 10.8. Бенчмарки

```go
var sink int

func BenchmarkSum(b *testing.B) {
    data := make([]int, 1000)
    b.ResetTimer()

    for i := 0; i < b.N; i++ {
        sink = Sum(data)
    }
}
```

```bash
go test -bench=. -benchmem ./...
```

Правила:

- `b.ResetTimer` после подготовки данных;
- результат складывайте в глобальную переменную, чтобы компилятор не выбросил вычисление;
- `-benchmem` показывает аллокации;
- сравнивайте с `benchstat`;
- не делайте выводов по одному запуску.

## 10.9. Фаззинг

```go
func FuzzEvalPostfix(f *testing.F) {
    f.Add([]byte("2 3 +"))
    f.Add([]byte("1 0 /"))

    f.Fuzz(func(t *testing.T, data []byte) {
        tokens := strings.Fields(string(data))
        _, _ = EvalPostfix(tokens) // не должно паниковать
    })
}
```

```bash
go test -fuzz=FuzzEvalPostfix -fuzztime=30s
```

Фаззинг ищет паники и неожиданные входы. Найденный кейс сохраняется в `testdata/fuzz`.

## 10.10. Флаги `go test`

| Флаг | Что делает |
|------|------------|
| `-v` | подробный вывод |
| `-run` | фильтр тестов |
| `-bench` | бенчмарки |
| `-race` | детектор гонок |
| `-count=1` | отключить кеш результатов |
| `-shuffle=on` | случайный порядок тестов |
| `-timeout` | таймаут |
| `-short` | короткий режим |
| `-cover` | покрытие |
| `-fuzz` | фаззинг |

`-count=1` полезен, когда тест кешируется, а вы хотите реальный запуск. `-shuffle=on` помогает найти зависимость тестов от порядка.

## 10.11. Частые ошибки

1. Тесты зависят от порядка выполнения.
2. Глобальное состояние не сбрасывается между тестами.
3. `time.Sleep` вместо синхронизации.
4. Мокают всё, включая чистые функции.
5. Проверяют реализацию, а не поведение.
6. Забывают `defer resp.Body.Close()` в HTTP-тестах.
7. Не чистят temp-файлы/контейнеры.
8. Игнорируют `-race`.
9. Пишут тесты только на happy path.
10. Гонятся за 100% покрытием.

## 10.12. Частые вопросы

1. Какие уровни тестов бывают?
2. Что такое table-driven test и зачем он нужен?
3. Зачем `t.Helper`, `t.Cleanup`, `t.TempDir`?
4. Как тестировать HTTP-обработчики?
5. Как тестировать БД?
6. Когда использовать моки, а когда реальную зависимость?
7. Что такое contract testing?
8. Что показывает покрытие и чего не показывает?
9. Как писать бенчмарки?
10. Что такое фаззинг?
11. Зачем `-race` и `-count=1`?
12. Как тестировать конкурентный код?

## 10.13. Источники

- Документация `testing`: <https://pkg.go.dev/testing>
- Go Blog. Table Driven Tests: <https://go.dev/wiki/TableDrivenTests>
- Go Blog. Fuzzing: <https://go.dev/doc/fuzz/>
- Go Blog. Profiling Go Programs: <https://go.dev/blog/pprof>
- `httptest`: <https://pkg.go.dev/net/http/httptest>
- `testcontainers-go`: <https://golang.testcontainers.org/>
- Pact. Contract testing: <https://docs.pact.io/>
- `go.uber.org/mock`: <https://github.com/uber-go/mock>
- `testify`: <https://github.com/stretchr/testify>
- Репозиторий курса, лекция 1 (tests): <https://github.com/MaxHayter/mipt-mts-golang-autumn-2026/tree/master/lectures/lecture-01>
- Домашнее задание №1 (табличные тесты): <https://github.com/MaxHayter/mipt-mts-golang-autumn-2026/tree/master/homeworks/homework-01>
- Домашнее задание №3 (`go test -race`): <https://github.com/MaxHayter/mipt-mts-golang-autumn-2026/tree/master/homeworks/homework-03>
