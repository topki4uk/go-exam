# 2. `context` и паттерны конкурентности

`context` — стандартный способ передавать отмену, дедлайн и небольшие request-scoped значения через цепочку вызовов. Паттерны конкурентности — типовые схемы организации горутин: worker pool, fan-in/fan-out, pipeline, semaphore, errgroup.

## 2.1. Зачем нужен `context`

Представьте HTTP-запрос: клиент обновил страницу и ушёл. Серверу больше не нужно:

- ждать ответа от БД;
- ходить в другой сервис;
- считать тяжёлую функцию;
- держать горутины, которые никто не будет читать.

`context.Context` позволяет одной отменой (или дедлайном) остановить всю цепочку операций.

```go
func handler(w http.ResponseWriter, r *http.Request) {
    ctx := r.Context()
    data, err := loadData(ctx)
    if err != nil {
        // ...
    }
    _ = data
}
```

Интерфейс:

```go
type Context interface {
    Deadline() (deadline time.Time, ok bool)
    Done() <-chan struct{}
    Err() error
    Value(key any) any
}
```

- `Done` закрывается при отмене или истечении дедлайна;
- `Err` возвращает `context.Canceled` или `context.DeadlineExceeded` после закрытия `Done`; до этого — `nil`;
- `Deadline` сообщает дедлайн, если он есть;
- `Value` достаёт значение из цепочки контекстов.

## 2.2. Создание контекстов

### Корневые

```go
ctx := context.Background() // обычно в main, тестах, на верхнем уровне
ctx := context.TODO()       // временная заглушка, когда контекст ещё не продуман
```

Оба возвращают пустой контекст, который никогда не отменяется. `TODO` — маркер «надо будет заменить», а не отдельное поведение.

### `WithCancel`

```go
ctx, cancel := context.WithCancel(context.Background())
defer cancel() // обязательно, иначе утечка

go func() {
    <-ctx.Done()
    fmt.Println("отменено:", ctx.Err())
}()

cancel()
```

`cancel` нужно вызывать всегда, даже если отмена не нужна: он освобождает ресурсы, связанные с контекстом. `go vet` умеет находить потерянные cancel-функции.

### `WithTimeout` и `WithDeadline`

```go
ctx, cancel := context.WithTimeout(context.Background(), 2*time.Second)
defer cancel()

select {
case <-time.After(5 * time.Second):
    fmt.Println("долгая операция")
case <-ctx.Done():
    fmt.Println("таймаут:", ctx.Err()) // context deadline exceeded
}
```

`WithTimeout(parent, d)` — это по сути `WithDeadline(parent, time.Now().Add(d))`. Если у родителя дедлайн раньше, дочерний получит более ранний срок.

### `WithValue`

```go
type ctxKey string

const userIDKey ctxKey = "userID"

ctx = context.WithValue(ctx, userIDKey, 42)
id, ok := ctx.Value(userIDKey).(int)
```

Правила:

- ключ должен быть сравнимым и не строковым литералом в общем пространстве имён — используйте собственный неэкспортируемый тип;
- значения — только request-scoped метаданные (ID запроса, данные аутентификации), а не параметры бизнес-логики;
- не передавайте через контекст обязательные зависимости (БД, логгер, конфиг) — это делает код неявным;
- `Value` не должен паниковать и не должен делать тяжёлых вычислений.

### `WithCancelCause`, `WithoutCancel`, `AfterFunc`

В современных версиях Go есть:

- `context.WithCancelCause` — отмена с причиной, `context.Cause(ctx)` возвращает её;
- `context.WithoutCancel` — контекст без отмены родителя (полезно для фоновой задачи, которая должна дожить до конца);
- `context.AfterFunc` — выполнить функцию после отмены.

Эти инструменты стоит упомянуть, но злоупотреблять ими не нужно.

## 2.3. Правила работы с контекстом

1. `context.Context` — **первый параметр** функции, обычно `ctx context.Context`.
2. Не храните контекст в структуре. Передавайте его явно в методы.
3. Всегда вызывайте `cancel`, полученный от `WithCancel`/`WithTimeout`/`WithDeadline`.
4. Не передавайте `nil` вместо контекста: используйте `context.Background()` или `context.TODO()`.
5. Отмена родителя отменяет всех потомков; отмена потомка не отменяет родителя.
6. Проверяйте `ctx.Done()` в длинных циклах и перед блокирующими операциями.
7. Возвращайте `ctx.Err()` или оборачивайте его, чтобы вызывающий понимал причину.
8. Не используйте контекст как контейнер для зависимостей.
9. Не создавайте собственные реализации `Context` без крайней необходимости.

### Пример корректной отмены

```go
func process(ctx context.Context, items []Item) error {
    for _, item := range items {
        select {
        case <-ctx.Done():
            return ctx.Err()
        default:
        }

        if err := handle(ctx, item); err != nil {
            return fmt.Errorf("handle item: %w", err)
        }
    }
    return nil
}
```

Если `handle` сам принимает контекст и умеет отменяться, дополнительная проверка может быть не нужна, но в длинных циклах она дешева и полезна.

### Отмена HTTP-запроса

```go
func (c *Client) GetUser(ctx context.Context, id int) (*User, error) {
    req, err := http.NewRequestWithContext(ctx, http.MethodGet, fmt.Sprintf("https://api.example.com/users/%d", id), nil)
    if err != nil {
        return nil, err
    }

    resp, err := c.httpClient.Do(req)
    if err != nil {
        return nil, err
    }
    defer resp.Body.Close()

    var u User
    if err := json.NewDecoder(resp.Body).Decode(&u); err != nil {
        return nil, err
    }
    return &u, nil
}
```

Когда клиент закрывает соединение, `r.Context()` отменяется, и `Do`/чтение тела завершаются с ошибкой.

## 2.4. Паттерн worker pool

Ограничивает число одновременно работающих горутин.

```go
func workerPool(ctx context.Context, jobs <-chan Job, workers int) <-chan Result {
    out := make(chan Result)

    var wg sync.WaitGroup
    wg.Add(workers)

    for i := 0; i < workers; i++ {
        go func() {
            defer wg.Done()
            for {
                select {
                case <-ctx.Done():
                    return
                case job, ok := <-jobs:
                    if !ok {
                        return
                    }
                    select {
                    case out <- process(job):
                    case <-ctx.Done():
                        return
                    }
                }
            }
        }()
    }

    go func() {
        wg.Wait()
        close(out)
    }()

    return out
}
```

Важно: при отправке результата тоже нужен `select` с `ctx.Done()`, иначе воркер может навсегда зависнуть, если потребитель ушёл.

## 2.5. Fan-out / fan-in

**Fan-out** — несколько горутин читают из одного канала и обрабатывают задачи параллельно. **Fan-in** — несколько каналов сливаются в один.

```go
func fanIn(ctx context.Context, chans ...<-chan int) <-chan int {
    out := make(chan int)
    var wg sync.WaitGroup

    wg.Add(len(chans))
    for _, ch := range chans {
        go func(c <-chan int) {
            defer wg.Done()
            for {
                select {
                case v, ok := <-c:
                    if !ok {
                        return
                    }
                    select {
                    case out <- v:
                    case <-ctx.Done():
                        return
                    }
                case <-ctx.Done():
                    return
                }
            }
        }(ch)
    }

    go func() {
        wg.Wait()
        close(out)
    }()

    return out
}
```

## 2.6. Pipeline

Конвейер из этапов, каждый этап — горутина (или группа), выход одного канала — вход следующего.

```go
func generate(ctx context.Context, nums ...int) <-chan int {
    out := make(chan int)
    go func() {
        defer close(out)
        for _, n := range nums {
            select {
            case out <- n:
            case <-ctx.Done():
                return
            }
        }
    }()
    return out
}

func square(ctx context.Context, in <-chan int) <-chan int {
    out := make(chan int)
    go func() {
        defer close(out)
        for n := range in {
            select {
            case out <- n * n:
            case <-ctx.Done():
                return
            }
        }
    }()
    return out
}

func main() {
    ctx, cancel := context.WithCancel(context.Background())
    defer cancel()

    for v := range square(ctx, generate(ctx, 1, 2, 3, 4)) {
        fmt.Println(v)
        if v == 9 {
            cancel() // останавливаем весь конвейер
            break
        }
    }
}
```

Правила хорошего конвейера:

- каждый этап закрывает свой выходной канал;
- при отмене этап завершается, а не висит на отправке;
- не накапливайте все элементы без необходимости;
- ошибки передавайте отдельным каналом или через `errgroup`.

## 2.7. Semaphore

Семафор ограничивает число одновременных операций. Простейшая реализация — буферизированный канал.

```go
sem := make(chan struct{}, 3) // не более 3 одновременно

for _, task := range tasks {
    sem <- struct{}{} // занимаем слот
    go func(t Task) {
        defer func() { <-sem }()
        process(t)
    }(task)
}

// дождаться всех, если нужно
for i := 0; i < cap(sem); i++ {
    sem <- struct{}{}
}
```

В реальном коде лучше использовать `golang.org/x/sync/semaphore`, который умеет работать с весами и контекстом:

```go
sem := semaphore.NewWeighted(3)

if err := sem.Acquire(ctx, 1); err != nil {
    return err
}
defer sem.Release(1)
```

Семафор и worker pool решают похожую задачу. Worker pool — фиксированное число воркеров и очередь задач. Семафор — ограничение на число одновременно выполняющихся операций, при этом горутин может быть больше.

## 2.8. `errgroup`

`golang.org/x/sync/errgroup` — удобная обёртка над `WaitGroup` с обработкой ошибок и контекстом.

```go
import "golang.org/x/sync/errgroup"

func loadAll(ctx context.Context) error {
    g, ctx := errgroup.WithContext(ctx)

    var user *User
    var orders []Order

    g.Go(func() error {
        var err error
        user, err = fetchUser(ctx)
        return err
    })

    g.Go(func() error {
        var err error
        orders, err = fetchOrders(ctx)
        return err
    })

    if err := g.Wait(); err != nil {
        return fmt.Errorf("load: %w", err)
    }

    _ = user
    _ = orders
    return nil
}
```

Особенности:

- `errgroup.WithContext` отменяет контекст при первой ошибке;
- `Wait` возвращает первую ошибку (в современных версиях — первую по времени);
- без `WithContext` отмены нет, но ошибки всё равно собираются;
- `SetLimit(n)` ограничивает число одновременно запущенных функций;
- `TryGo` позволяет не блокироваться, если лимит достигнут.

Важно: переменные, в которые пишут горутины (`user`, `orders`), не должны читаться до `Wait`. После `Wait` чтение безопасно, потому что `Wait` синхронизирует завершение.

## 2.9. Конкурентность ≠ параллелизм

- **Конкурентность** — структура программы: несколько задач могут выполняться независимо и прогрессировать, даже на одном ядре.
- **Параллелизм** — одновременное исполнение на нескольких ядрах.

Go позволяет писать конкурентный код, а `GOMAXPROCS` определяет, сколько ядер реально задействуется. Конкурентная программа может быть параллельной, но не обязана.

## 2.10. Частые ошибки

1. Забыли `cancel()` — утечка таймера и горутин.
2. Передали `nil` в `context.WithCancel` — panic.
3. Хранят контекст в структуре и используют после завершения запроса.
4. Используют `context.WithValue` для обязательных зависимостей.
5. Игнорируют `ctx.Done()` при отправке в канал — воркеры висят.
6. Возвращают `ctx.Err()` без обёртки — теряется контекст ошибки.
7. Создают горутины без ограничения — взрывной рост.
8. Ждут завершения через `Sleep` вместо `WaitGroup`/`errgroup`.
9. Пишут в общие переменные из горутин без синхронизации.
10. Думают, что `errgroup` отменяет уже выполняющуюся функцию — функция должна сама проверять контекст.

## 2.11. Частые вопросы

1. Зачем нужен `context`?
2. Чем `WithTimeout` отличается от `WithDeadline`?
3. Что возвращает `ctx.Err()` до и после отмены?
4. Отменяет ли отмена дочернего контекста родительский?
5. Почему `cancel` нужно вызывать даже без отмены?
6. Что можно и нельзя класть в `WithValue`?
7. Как отменить HTTP-запрос?
8. Чем worker pool отличается от семафора?
9. Как устроен fan-in/fan-out?
10. Что делает `errgroup.WithContext` при ошибке?
11. Как избежать утечки горутин в конвейере?
12. Чем конкурентность отличается от параллелизма?

## 2.12. Источники

- Go Blog. Go Concurrency Patterns: Context: <https://go.dev/blog/context>
- Документация `context`: <https://pkg.go.dev/context>
- Go Blog. Pipelines and cancellation: <https://go.dev/blog/pipelines>
- Документация `golang.org/x/sync/errgroup`: <https://pkg.go.dev/golang.org/x/sync/errgroup>
- Документация `golang.org/x/sync/semaphore`: <https://pkg.go.dev/golang.org/x/sync/semaphore>
- Go by Example. Worker Pools: <https://gobyexample.com/worker-pools>
- Репозиторий курса, лекция 4 (context, errgroup, workerpool, ratelimit): <https://github.com/MaxHayter/mipt-mts-golang-autumn-2026/tree/master/lectures/lecture-04>
- Домашнее задание №3 (конвейер, воркер-пул): <https://github.com/MaxHayter/mipt-mts-golang-autumn-2026/tree/master/homeworks/homework-03>
