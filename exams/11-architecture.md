# 11. Паттерны и архитектура

Эта тема — про границы и зависимости: как разложить код по пакетам, чтобы бизнес-логику можно было тестировать без HTTP и БД, и какие паттерны помогают, когда приложение превращается из монолита в набор взаимодействующих сервисов.

Материал опирается на лекцию 13 курса. В ней на одном сервисе заказов последовательно показано:

1. «Плохой» пример — вся логика в `main` и HTTP-обработчике.
2. Слои и инверсия зависимостей — `cmd`, `internal/httpapi`, `internal/order`, `internal/memory`.
3. Паттерны Go-кода — functional options, strategy, decorator.
4. Паттерны надёжности распределённых систем — transactional outbox, saga, retry, circuit breaker.

## 11.1. Зачем архитектура: «плохой» пример

В лекции есть папка `0_bad_example` — намеренно плохой сервис заказов. Вся работа с данными, бизнес-правила и HTTP собраны в одном файле:

```go
var (
    orderDB       = make(map[int64]Order)
    nextID  int64 = 1
)

func createOrderHandler(w http.ResponseWriter, r *http.Request) {
    var order Order
    if err := json.NewDecoder(r.Body).Decode(&order); err != nil {
        http.Error(w, "bad body", http.StatusBadRequest)
        return
    }
    for _, item := range order.Items {
        order.Total += item.UnitPrice * int64(item.Quantity)
    }
    order.ID = nextID
    nextID++
    orderDB[order.ID] = order
    w.Header().Set("Content-Type", "application/json")
    w.WriteHeader(http.StatusCreated)
    _ = json.NewEncoder(w).Encode(order)
}
```

Чем это плохо:

- **Гонка данных.** `orderDB` и `nextID` — глобальные переменные без мьютекса; два одновременных запроса портят мапу.
- **Нет валидации.** Отрицательное количество, пустой `SKU`, переполнение `int64` при умножении — всё принимается.
- **Бизнес-логика в транспорте.** Подсчёт суммы и проверки живут в HTTP-обработчике. Их нельзя вызвать из другого места и трудно тестировать.
- **Нет слоя хранения.** Заменить in-memory мапу на Postgres, не переписывая обработчик, невозможно.
- **Всё в `package main`.** Нет переиспользуемых пакетов и явных контрактов.

Дальше в лекции показано, как этот же сервис выглядит после разделения на слои.

## 11.2. Слои и направление зависимостей

Структура «хорошего» примера из `01-architecture`:

```text
01-architecture/
├── cmd/
│   └── server/
│       └── main.go          // сборка зависимостей и запуск
└── internal/
    ├── httpapi/
    │   └── handler.go       // HTTP-адаптер
    ├── memory/
    │   └── order.go         // адаптер хранения (in-memory)
    └── order/
        ├── order.go         // домен, сервис, интерфейс Repository
        └── order_test.go    // тесты бизнес-логики без HTTP и БД
```

![Слои приложения и направление зависимостей](../images/architecture-layers.svg)

Правило простое: `httpapi` и `memory` знают про `order`, а `order` не знает ни про HTTP, ни про хранилище. `cmd/server` знает про всех и связывает их. Такую раскладку называют слоистой (или чистой) архитектурой: зависимости направлены внутрь, к домену, а внешние детали подключаются через интерфейсы.

### Домен и сервис: пакет `order`

Пакет `order` содержит сущности, бизнес-правила, ошибки, сервис и **порт** хранения — интерфейс `Repository`.

```go
package order

import (
    "context"
    "errors"
    "fmt"
    "strings"
)

const MaxTotal int64 = 100_000

var (
    ErrInvalid       = errors.New("invalid order")
    ErrNotFound      = errors.New("order not found")
    ErrLimitExceeded = errors.New("order total exceeds limit")
)

type Item struct {
    SKU       string // артикул товара
    Quantity  int    // количество единиц
    UnitPrice int64  // цена за единицу в копейках
}

type Order struct {
    ID    int64
    Items []Item
    Total int64
}

// New проверяет позиции, считает сумму и создаёт заказ.
func New(items []Item) (Order, error) {
    if len(items) == 0 {
        return Order{}, ErrInvalid
    }
    normalized := make([]Item, len(items))
    var total int64
    for i, item := range items {
        item.SKU = strings.TrimSpace(item.SKU)
        if item.SKU == "" || item.Quantity <= 0 || item.UnitPrice <= 0 {
            return Order{}, ErrInvalid
        }
        quantity := int64(item.Quantity)
        if item.UnitPrice > MaxTotal/quantity {
            return Order{}, ErrLimitExceeded
        }
        lineTotal := item.UnitPrice * quantity
        if total > MaxTotal-lineTotal {
            return Order{}, ErrLimitExceeded
        }
        total += lineTotal
        normalized[i] = item
    }
    return Order{Items: normalized, Total: total}, nil
}
```

Обратите внимание на проверки: деление `MaxTotal/quantity` защищает от переполнения при умножении, а `total > MaxTotal-lineTotal` — от переполнения при сложении. Это дешёвая и надёжная альтернатива «проверим потом».

Порт хранения объявлен в домене:

```go
type Repository interface {
    Create(context.Context, Order) (Order, error)
    ByID(context.Context, int64) (Order, error)
}
```

Сервис зависит от интерфейса, а не от конкретной БД:

```go
type Service struct {
    repo Repository
}

func NewService(repo Repository) *Service {
    return &Service{repo: repo}
}

func (s *Service) Place(ctx context.Context, items []Item) (Order, error) {
    o, err := New(items) // сначала бизнес-правила
    if err != nil {
        return Order{}, err
    }
    o, err = s.repo.Create(ctx, o)
    if err != nil {
        return Order{}, fmt.Errorf("place order: %w", err)
    }
    return o, nil
}

func (s *Service) Get(ctx context.Context, id int64) (Order, error) {
    if id <= 0 {
        return Order{}, ErrInvalid
    }
    o, err := s.repo.ByID(ctx, id)
    if err != nil {
        return Order{}, fmt.Errorf("get order: %w", err)
    }
    return o, nil
}
```

`Service` не импортирует ни `net/http`, ни `database/sql`. Его можно проверить обычным unit-тестом.

### Адаптер хранения: пакет `memory`

`OrderStore` реализует `order.Repository`. Компилятор проверяет контракт строкой `var _`:

```go
package memory

import (
    "context"
    "sync"

    "lecture13/01-architecture/internal/order"
)

type OrderStore struct {
    mu     sync.RWMutex
    nextID int64
    items  map[int64]order.Order
}

func NewOrderStore() *OrderStore {
    return &OrderStore{nextID: 1, items: make(map[int64]order.Order)}
}

var _ order.Repository = (*OrderStore)(nil) // контракт проверяется при компиляции

func (s *OrderStore) Create(ctx context.Context, o order.Order) (order.Order, error) {
    if err := ctx.Err(); err != nil {
        return order.Order{}, err
    }
    s.mu.Lock()
    defer s.mu.Unlock()
    o.ID = s.nextID
    s.nextID++
    s.items[o.ID] = o
    return o, nil
}

func (s *OrderStore) ByID(ctx context.Context, id int64) (order.Order, error) {
    if err := ctx.Err(); err != nil {
        return order.Order{}, err
    }
    s.mu.RLock()
    defer s.mu.RUnlock()
    o, ok := s.items[id]
    if !ok {
        return order.Order{}, order.ErrNotFound
    }
    return o, nil
}
```

Здесь уже есть мьютекс, проверка контекста и нормальная ошибка `ErrNotFound` вместо «просто false».

### HTTP-адаптер: пакет `httpapi`

`httpapi` зависит от **своего** маленького интерфейса, а не от всего домена:

```go
type Orders interface {
    Place(context.Context, []order.Item) (order.Order, error)
    Get(context.Context, int64) (order.Order, error)
}
```

Обработчик отвечает только за транспорт: разбор JSON, вызов сценария и перевод ошибок в HTTP-статусы.

```go
func NewHandler(orders Orders) http.Handler {
    mux := http.NewServeMux()

    mux.HandleFunc("POST /orders", func(w http.ResponseWriter, r *http.Request) {
        var req createRequest
        dec := json.NewDecoder(http.MaxBytesReader(w, r.Body, 1<<20))
        dec.DisallowUnknownFields()
        if err := dec.Decode(&req); err != nil {
            writeError(w, order.ErrInvalid)
            return
        }
        items := make([]order.Item, len(req.Items))
        for i, item := range req.Items {
            items[i] = order.Item{SKU: item.SKU, Quantity: item.Quantity, UnitPrice: item.UnitPrice}
        }
        o, err := orders.Place(r.Context(), items)
        if err != nil {
            writeError(w, err)
            return
        }
        writeJSON(w, http.StatusCreated, o)
    })

    mux.HandleFunc("GET /orders/{id}", func(w http.ResponseWriter, r *http.Request) {
        id, err := strconv.ParseInt(r.PathValue("id"), 10, 64)
        if err != nil {
            writeError(w, order.ErrInvalid)
            return
        }
        o, err := orders.Get(r.Context(), id)
        if err != nil {
            writeError(w, err)
            return
        }
        writeJSON(w, http.StatusOK, o)
    })

    return mux
}
```

Ошибки домена переводятся в статусы в одном месте:

```go
func writeError(w http.ResponseWriter, err error) {
    status := http.StatusInternalServerError
    switch {
    case errors.Is(err, order.ErrInvalid):
        status = http.StatusBadRequest
    case errors.Is(err, order.ErrNotFound):
        status = http.StatusNotFound
    case errors.Is(err, order.ErrLimitExceeded):
        status = http.StatusUnprocessableEntity
    }
    http.Error(w, http.StatusText(status), status)
}
```

`http.MaxBytesReader` ограничивает тело запроса, `DisallowUnknownFields` не даёт молча игнорировать опечатки в JSON, а `r.Context()` передаёт отмену запроса в сервис и хранилище.

### Сборка зависимостей: `cmd/server/main.go`

`main` — единственное место, где создаются конкретные типы:

```go
func main() {
    store := memory.NewOrderStore()
    service := order.NewService(store)
    handler := httpapi.NewHandler(service)

    server := &http.Server{
        Addr:              ":8080",
        Handler:           handler,
        ReadHeaderTimeout: 5 * time.Second,
    }
    log.Println("orders: http://localhost:8080")
    log.Fatal(server.ListenAndServe())
}
```

Схема зависимостей: `memory.OrderStore` → (`order.Repository`) ← `order.Service` → (`httpapi.Orders`) ← `httpapi.NewHandler`. Стрелки «реализует» направлены к интерфейсам, а не к конкретным пакетам.

Сборка через конструкторы (`NewService(repo)`, `NewHandler(service)`) — это ручной dependency injection. В больших проектах его автоматизируют генерацией (`google/wire`) или контейнером (`uber-go/fx`), но начинать стоит с явной сборки в `main`.

### Тестирование без инфраструктуры

Благодаря порту бизнес-логику тестируют со стабом вместо БД:

```go
type repositoryStub struct {
    created Order
    calls   int
}

func (r *repositoryStub) Create(_ context.Context, o Order) (Order, error) {
    r.calls++
    o.ID = 7
    r.created = o
    return o, nil
}

func (r *repositoryStub) ByID(context.Context, int64) (Order, error) {
    return Order{}, ErrNotFound
}

func TestPlaceValidatesBeforeStorage(t *testing.T) {
    repo := &repositoryStub{}
    service := NewService(repo)
    _, err := service.Place(context.Background(), []Item{
        {SKU: "book", Quantity: 0, UnitPrice: 2500},
    })
    if !errors.Is(err, ErrInvalid) {
        t.Fatalf("got %v, want ErrInvalid", err)
    }
    if repo.calls != 0 {
        t.Fatalf("storage called %d times", repo.calls)
    }
}
```

Тест проверяет важное свойство: невалидный заказ не доходит до хранилища.

## 11.3. SOLID и инверсия зависимостей на практике

SOLID в Go — это не про классы и наследование, а про границы и интерфейсы. На примере выше:

| Принцип | Как проявляется в коде |
|---------|------------------------|
| **S** — единственная ответственность | `order.New` валидирует и считает сумму, `httpapi` отвечает за транспорт, `memory` — за хранение |
| **O** — открытость к расширению | Новое хранилище (Postgres) — новый тип, реализующий `order.Repository`; домен не меняется |
| **L** — подстановка | Любая реализация `Repository` должна возвращать `ErrNotFound` для отсутствующей записи, а не панику |
| **I** — разделение интерфейсов | `httpapi.Orders` содержит только `Place` и `Get`, а не весь репозиторий |
| **D** — инверсия зависимостей | `order.Service` зависит от интерфейса `Repository`; конкретный `OrderStore` передаётся из `main` |

Ключевая мысль: интерфейс объявляют там, где он **используется**. `order.Repository` нужен сервису, поэтому он в домене. `httpapi.Orders` нужен обработчику, поэтому он в `httpapi`. Это делает зависимости явными и не заставляет домен знать о потребителях.

## 11.4. Go layout: `cmd`, `internal`, `pkg`

Лекционный пример использует стандартную раскладку Go-приложения:

```text
project/
├── cmd/
│   └── server/
│       └── main.go      // точка входа, сборка зависимостей
├── internal/
│   ├── httpapi/         // транспорт
│   ├── memory/          // хранилище
│   └── order/           // домен
├── go.mod
└── go.sum
```

- **`cmd/<binary>/main.go`** — точки входа. В `main` только сборка зависимостей, конфигурация и запуск. Бизнес-логики здесь нет.
- **`internal/`** — пакеты, которые может импортировать только код из родительской директории. Это ограничение компилятора, а не соглашение. Для приложения почти всё кладут сюда.
- **`pkg/`** — неофициальная договорённость для кода, который могут импортировать другие проекты. Если проект — приложение, `pkg` может вообще не быть. Не складывайте туда всё подряд.
- **`api/`, `migrations/`, `deployments/`, `configs/`** — контракты (OpenAPI, protobuf), SQL-миграции, Docker/K8s-манифесты, примеры конфигов без секретов.

Правило: чем меньше публичная поверхность, тем проще поддерживать совместимость. `internal` — самый простой способ её ограничить.

## 11.5. Функциональные опции (functional options)

Паттерн из `05-options` решает проблему конструктора с десятком необязательных параметров. Вместо длинного списка аргументов передают функции-настройки:

```go
type Client struct {
    baseURL    string
    timeout    time.Duration
    httpClient *http.Client
    userAgent  string
    retries    int
}

type Option func(*Client) error

func WithTimeout(d time.Duration) Option {
    return func(c *Client) error {
        if d <= 0 {
            return errors.New("timeout must be positive")
        }
        c.timeout = d
        return nil
    }
}

func WithUserAgent(value string) Option {
    return func(c *Client) error {
        if value == "" {
            return errors.New("user agent must not be empty")
        }
        c.userAgent = value
        return nil
    }
}

func WithRetries(n int) Option {
    return func(c *Client) error {
        if n < 0 || n > 5 {
            return errors.New("retries must be between 0 and 5")
        }
        c.retries = n
        return nil
    }
}

func NewClient(baseURL string, opts ...Option) (*Client, error) {
    if baseURL == "" {
        return nil, errors.New("base URL must not be empty")
    }
    c := &Client{
        baseURL:   baseURL,
        timeout:   2 * time.Second,
        userAgent: "course-client/1.0",
    }
    for _, opt := range opts {
        if err := opt(c); err != nil {
            return nil, fmt.Errorf("apply option: %w", err)
        }
    }
    c.httpClient = &http.Client{Timeout: c.timeout}
    return c, nil
}
```

Использование:

```go
client, err := NewClient(
    "https://api.example.com",
    WithTimeout(1500*time.Millisecond),
    WithRetries(2),
)
```

Плюсы:

- значения по умолчанию остаются в конструкторе;
- каждая опция валидирует свой параметр и возвращает понятную ошибку;
- вызов читается как конфигурация, лишние параметры не нужны.

Минусы: больше кода, чем у простой структуры конфигурации; порядок применения опций может влиять на результат, если опции перезаписывают друг друга. Для маленького набора настроек достаточно `Config`-структуры.

## 11.6. Strategy и Decorator

### Strategy

Стратегия — это взаимозаменяемый алгоритм за интерфейсом. В `06-strategy` `Checkout` не знает, как считается скидка, он получает `Pricing`:

```go
type Pricing interface {
    Price(subtotal int) (int, error)
}

type PercentOff struct {
    Percent int
}

func (p PercentOff) Price(subtotal int) (int, error) {
    if p.Percent < 0 || p.Percent > 100 {
        return 0, fmt.Errorf("invalid percent: %d", p.Percent)
    }
    return subtotal * (100 - p.Percent) / 100, nil
}

type Checkout struct {
    pricing Pricing
}

func (c Checkout) Total(subtotal int) (int, error) {
    if subtotal < 0 {
        return 0, fmt.Errorf("negative subtotal: %d", subtotal)
    }
    return c.pricing.Price(subtotal)
}
```

Новую скидку добавляют новым типом, не меняя `Checkout`:

```go
type PricingFunc func(subtotal int) (int, error)

func (f PricingFunc) Price(subtotal int) (int, error) {
    return f(subtotal)
}

fixed := PricingFunc(func(subtotal int) (int, error) {
    if subtotal < 500 {
        return subtotal, nil
    }
    return subtotal - 500, nil
})
```

`PricingFunc` — это адаптер: обычная функция удовлетворяет интерфейсу `Pricing`. Такой приём часто используют, чтобы не заводить отдельный тип ради одной стратегии.

### Decorator

Декоратор оборачивает тот же интерфейс и добавляет поведение, не меняя реализацию:

```go
type PricingWithLog struct {
    Next Pricing
}

func (p PricingWithLog) Price(subtotal int) (int, error) {
    total, err := p.Next.Price(subtotal)
    fmt.Printf("decorator: subtotal=%d total=%d err=%v\n", subtotal, total, err)
    return total, err
}
```

`PricingWithLog` можно надеть на любую стратегию:

```go
checkout := Checkout{pricing: PricingWithLog{Next: PercentOff{Percent: 10}}}
```

Разница: **strategy** выбирает алгоритм, **decorator** добавляет к нему поведение (логирование, метрики, кеш, retry). Middleware в HTTP — тот же декоратор.

## 11.7. Repository, Service, Adapter, Factory

Эти паттерны уже встречались в примере; сведём их вместе.

| Паттерн | Роль | Пример из лекции |
|---------|------|------------------|
| **Repository** | Инкапсулирует доступ к данным за интерфейсом | `order.Repository`, `memory.OrderStore` |
| **Service** | Содержит бизнес-сценарий и координирует зависимости | `order.Service.Place`, `order.Service.Get` |
| **Adapter** | Преобразует один интерфейс в другой | `httpapi` превращает HTTP/JSON в вызов `order.Service` |
| **Factory** | Создаёт объект с валидацией и настройкой | `order.New`, `order.NewService`, `httpapi.NewHandler`, `NewClient` |
| **Decorator** | Оборачивает поведение | `PricingWithLog` |
| **Strategy** | Выбирает алгоритм через интерфейс | `Pricing`, `PercentOff`, `PricingFunc` |

В Go фабрика — это обычно функция `New...`, а не отдельный класс. Репозиторий не обязан быть «универсальным CRUD»: если сложный запрос не ложится в интерфейс, лучше добавить отдельный метод или отдельный порт, чем протаскивать SQL наружу.

## 11.8. Transactional Outbox

Дальше начинаются паттерны для распределённых систем. Первый — **transactional outbox** из `02-outbox`.

### Проблема: dual write

Нужно сохранить заказ и отправить событие «начислить бонус». Наивно это два независимых действия:

```go
func PlaceWithoutOutbox(s *Store, publisher Publisher, total int64) error {
    o := s.SaveOrder(total) // 1. заказ сохранён
    return publisher.Publish(Event{ // 2. публикация
        ID:      fmt.Sprintf("event-%d", o.ID),
        OrderID: o.ID,
        Bonus:   o.Total / 100,
    })
}
```

Если публикация упала, заказ остался, а событие потеряно. Если поменять порядок (сначала публикация, потом сохранение), возникает обратная проблема — событие о заказе, который не сохранился. Две системы не могут быть изменены одной транзакцией.

### Решение: outbox в той же транзакции

Событие пишется в таблицу `outbox` **вместе** с заказом, в одной транзакции. Отдельный процесс `Relay` читает неотправленные события и публикует их в брокер. После успешной публикации запись удаляется.

![Transactional Outbox](../images/outbox-flow.svg)

Упрощённая транзакция из лекции:

```go
// saveOrder создаёт заказ с новым ID и кладёт его в переданную map.
func saveOrder(nextID *int, orders map[int]Order, total int64) Order {
    o := Order{ID: *nextID, Total: total}
    *nextID++
    orders[o.ID] = o
    return o
}

type Tx struct {
    nextID int
    orders map[int]Order
    outbox []Event
}

func (s *Store) InTransaction(fn func(*Tx) error) error {
    s.mu.Lock()
    defer s.mu.Unlock()

    tx := &Tx{
        nextID: s.nextID,
        orders: make(map[int]Order, len(s.orders)),
        outbox: append([]Event(nil), s.outbox...),
    }
    for id, o := range s.orders {
        tx.orders[id] = o
    }

    if err := fn(tx); err != nil {
        return err // изменения tx не применяются
    }

    s.nextID = tx.nextID
    s.orders = tx.orders
    s.outbox = tx.outbox
    return nil
}

func PlaceWithOutbox(s *Store, total int64) error {
    return s.InTransaction(func(tx *Tx) error {
        o := saveOrder(&tx.nextID, tx.orders, total)
        tx.outbox = append(tx.outbox, Event{
            ID:      fmt.Sprintf("event-%d", o.ID),
            OrderID: o.ID,
            Bonus:   o.Total / 100,
        })
        return nil
    })
}
```

`Pending` возвращает копию очереди, `MarkSent` удаляет событие по ID. Relay публикует и удаляет запись только после успеха:

```go
type Publisher interface {
    Publish(Event) error
}

func Relay(s *Store, publisher Publisher) error {
    pending := s.Pending()
    if len(pending) == 0 {
        return nil
    }
    event := pending[0]
    if err := publisher.Publish(event); err != nil {
        return err // запись остаётся в outbox и будет повторена
    }
    s.MarkSent(event.ID)
    return nil
}
```

### Гарантия at-least-once

Если брокер принял событие, а `MarkSent` не выполнился (например, процесс упал), событие будет опубликовано повторно. Поэтому outbox даёт **at-least-once**, а не exactly-once.

Дубликаты должен безопасно обрабатывать потребитель. В лекции это `Consumer` с множеством уже увиденных ID:

```go
type Consumer struct {
    seen    map[string]bool
    bonuses map[int]int64
}

func (c *Consumer) Apply(event Event) bool {
    if c.seen == nil {
        c.seen = make(map[string]bool)
        c.bonuses = make(map[int]int64)
    }
    if c.seen[event.ID] {
        return false // дубликат, состояние не меняем
    }
    c.seen[event.ID] = true
    c.bonuses[event.OrderID] += event.Bonus
    return true
}
```

Итог: outbox решает проблему потери события при сбое между БД и брокером, но требует идемпотентного потребителя. В реальной системе `seen` хранят в БД или Redis, а не в памяти процесса.

## 11.9. Saga

**Saga** — способ выполнить распределённую «транзакцию» через последовательность локальных действий с компенсациями. Пример из `03-saga`: оформление заказа состоит из трёх шагов.

1. `Inventory.Reserve` — зарезервировать товар.
2. `Payment.Charge` — списать оплату.
3. `Delivery.Schedule` — запланировать доставку.

Если шаг падает, выполняются компенсации уже пройденных шагов в обратном порядке:

```go
func (s *OrderSaga) PlaceOrder(orderID string) error {
    if err := s.inventory.Reserve(orderID); err != nil {
        return fmt.Errorf("place order: reserve: %w", err)
    }
    if err := s.payment.Charge(orderID); err != nil {
        s.inventory.Release(orderID) // компенсация
        return fmt.Errorf("place order: charge: %w", err)
    }
    if err := s.delivery.Schedule(orderID); err != nil {
        s.payment.Refund(orderID)      // компенсация шага 2
        s.inventory.Release(orderID)   // компенсация шага 1
        return fmt.Errorf("place order: %w", err)
    }
    return nil
}
```

Компенсации должны быть **идемпотентными**: повторный `Refund` или `Release` не должен создавать новый эффект. В лекции это выражено явно:

```go
func (p *Payment) Refund(orderID string) bool {
    if p.status[orderID] != "charged" {
        return false // уже возвращено или не было списания
    }
    p.status[orderID] = "refunded"
    return true
}
```

Важные свойства и ограничения:

- **Нет изоляции.** Промежуточные состояния (`reserved`, `charged`) видны другим участникам, пока saga не завершилась.
- **Компенсация — не откат БД.** Это новое действие, которое отменяет эффект предыдущего; оно само может упасть и требует повторов.
- **Порядок важен.** Компенсации идут в обратном порядке к прямым действиям.
- **Оркестрация vs хореография.** В оркестрации есть координатор (как `OrderSaga`), который вызывает шаги. В хореографии сервисы реагируют на события друг друга без центрального координатора. Оркестрация проще для отладки, хореография — слабее связана.

Saga применяют, когда одна бизнес-операция затрагивает несколько сервисов и общую ACID-транзакцию построить нельзя.

## 11.10. Resilience: Retry и Circuit Breaker

Паттерны из `04-resilience` защищают от временных сбоев внешних сервисов.

### Retry с экспоненциальной задержкой

Повторять имеет смысл только **временные** ошибки. Постоянную ошибку (невалидный запрос) повторять бессмысленно.

```go
type WaitFunc func(context.Context, time.Duration) error

func Retry(ctx context.Context, maxAttempts int, baseDelay time.Duration, wait WaitFunc, op func() error) error {
    if maxAttempts <= 0 {
        return errors.New("max attempts must be positive")
    }
    for attempt := 1; attempt <= maxAttempts; attempt++ {
        err := op()
        if err == nil {
            return nil
        }
        if !errors.Is(err, ErrUnavailable) || attempt == maxAttempts {
            return err // постоянная ошибка или попытки кончились
        }
        delay := baseDelay * (1 << (attempt - 1)) // 1x, 2x, 4x, ...
        if err := wait(ctx, delay); err != nil {
            return err // отмена по контексту
        }
    }
    return nil
}
```

Правила:

- повторяйте только идемпотентные операции или операции, безопасные при повторе (например, по `orderID`);
- задержка должна расти, иначе повтор лишь усилит нагрузку на падающий сервис;
- `wait` обязан слушать `ctx.Done()`, иначе shutdown и таймауты не сработают;
- ограничивайте число попыток и общее время.

### Circuit Breaker

Предохранитель перестаёт вызывать сломанный сервис, чтобы не тратить ресурсы и не усугублять сбой. Три состояния:

| Состояние | Поведение |
|-----------|-----------|
| **Closed** | Вызовы проходят. Считаются подряд идущие ошибки. |
| **Open** | Вызовы сразу отклоняются `ErrCircuitOpen`, внешний сервис не дёргается. |
| **Half-Open** | После `cooldown` пропускается контрольная проба; успех → `Closed`, ошибка → снова `Open`. |

```go
type State string

const (
    Closed   State = "closed"
    Open     State = "open"
    HalfOpen State = "half-open"
)

type CircuitBreaker struct {
    threshold int
    cooldown  time.Duration
    state     State
    failures  int
    openedAt  time.Time
}

func (b *CircuitBreaker) Execute(now time.Time, op func() error) error {
    if b.state == Open {
        if now.Sub(b.openedAt) < b.cooldown {
            return ErrCircuitOpen
        }
        b.state = HalfOpen
    }

    err := op()

    if b.state == HalfOpen {
        if err != nil {
            b.open(now)
            return err
        }
        b.reset()
        return nil
    }

    if err == nil {
        b.failures = 0
        return nil
    }
    if errors.Is(err, ErrUnavailable) {
        b.failures++
        if b.failures >= b.threshold {
            b.open(now)
        }
    }
    return err
}
```

В лекции время передаётся параметром `now`, чтобы поведение было детерминированным и тестируемым без `time.Sleep`. В production-коде чаще используют `time.Now()` или внедряют часы.

Retry и circuit breaker дополняют друг друга: retry помогает пережить короткий сбой, breaker — не бить в сервис, который явно лежит.

## 11.11. Монолит vs микросервисы

| Критерий | Монолит | Микросервисы |
|----------|---------|--------------|
| Деплой | один артефакт | много независимых сервисов |
| Транзакции | локальные ACID | saga, outbox, eventual consistency |
| Масштабирование | целиком | по сервисам |
| Отладка | проще | сложнее, нужна трассировка |
| Связность | высокая внутри | слабая между сервисами |
| Инфраструктура | проще | брокеры, service discovery, observability |
| Стоимость | ниже на старте | выше |

Паттерны из этой темы (outbox, saga, retry, circuit breaker) нужны именно тогда, когда появляются сетевые границы. Пока приложение — модульный монолит с чёткими пакетами, большая часть этих проблем отсутствует. Начинать с микросервисов «на вырост» обычно дороже, чем выделить сервис позже.

Микросервисы оправданы, когда:

- несколько команд мешают друг другу в одном репозитории;
- разные части нагрузки нужно масштабировать независимо;
- есть чёткие bounded contexts;
- инфраструктура и культура (CI/CD, мониторинг, трассировка) готовы.

## 11.12. DDD обзорно

DDD (Domain-Driven Design) — подход к моделированию сложной предметной области. На собеседовании достаточно понимать термины и не тащить их в каждый проект.

- **Ubiquitous language** — единый язык бизнеса и кода. Если в коде `Order`, то и в обсуждении `Order`, а не «покупка» в одном месте и «заказ» в другом.
- **Bounded context** — граница, внутри которой модель имеет конкретный смысл. «Товар» в каталоге и «товар» на складе могут быть разными моделями.
- **Entity** — объект с идентичностью (`Order` с `ID`).
- **Value object** — неизменяемый объект без идентичности (`Money`, `Email`).
- **Aggregate** — кластер сущностей с корнем и инвариантами; изменения идут через корень.
- **Domain event** — факт, произошедший в домене (`OrderPlaced`).
- **Repository** — доступ к агрегатам.
- **Anti-corruption layer** — изоляция от чужой модели при интеграции.

В Go DDD выражается типами, пакетами и интерфейсами, а не отдельным фреймворком. CQRS и Event Sourcing — самостоятельные паттерны, их не нужно добавлять «для порядка».

## 11.13. Инфраструктура: Docker Compose, graceful shutdown, Makefile

Эти темы перечислены в программе и нужны для запуска сервиса, но не являются паттернами кода.

### Docker Compose

Compose описывает локальный стек сервисов:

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

- **services** — контейнеры;
- **networks** — изоляция и DNS-имена: сервис доступен по имени (`postgres`, `redis`);
- **volumes** — постоянное хранение данных;
- **depends_on + healthcheck** — порядок запуска;
- **environment** — конфигурация. В примере выше простые пароли допустимы только для локальной разработки; в проде секреты передают через `.env` или secret manager и не коммитят в репозиторий.

`docker compose up -d --wait` поднимает стек и ждёт healthcheck. `docker compose down` останавливает; `-v` удаляет volumes.

### Graceful shutdown

Приложение должно корректно завершаться по `SIGTERM`/`SIGINT`:

1. перестать принимать новые запросы;
2. дождаться активных запросов;
3. остановить фоновые задачи;
4. закрыть БД и брокер;
5. выйти с кодом 0.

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

    // остановить фоновые воркеры, дождаться wg.Wait(), закрыть БД
    log.Println("bye")
}
```

Важно:

- `os.Exit` пропускает `defer` — не используйте его в середине shutdown;
- `Shutdown` не ждёт hijacked-соединений (WebSocket) — их закрывают отдельно;
- таймаут shutdown должен быть меньше, чем даёт orchestrator (например, Kubernetes `terminationGracePeriodSeconds`);
- фоновые воркеры должны слушать `ctx.Done()`.

### Makefile

Makefile автоматизирует повторяющиеся команды:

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

Правила: `.PHONY` для целей без файлов, отступы — табы, переменные для команд, никаких секретов в Makefile.

## 11.14. Частые вопросы

1. Зачем разделять `cmd`, `internal` и доменный пакет?
2. Куда направлены зависимости в слоистой архитектуре?
3. Где объявлять интерфейс: в домене или у потребителя?
4. Что проверяет `var _ order.Repository = (*OrderStore)(nil)`?
5. Чем functional options лучше структуры конфигурации и когда хуже?
6. Чем strategy отличается от decorator?
7. Какую проблему решает transactional outbox?
8. Почему outbox даёт at-least-once, а не exactly-once?
9. Зачем потребителю нужна идемпотентность?
10. Что такое компенсация в saga и почему она должна быть идемпотентной?
11. Чем saga отличается от обычной транзакции?
12. Когда повторять операцию, а когда нет?
13. Зачем нужен circuit breaker и какие у него состояния?
14. Когда монолит лучше микросервисов?
15. Что такое bounded context?

## 11.15. Источники

- Репозиторий курса, лекция 13 «Архитектура и паттерны»: <https://github.com/MaxHayter/mipt-mts-golang-autumn-2026/tree/master/lectures/lecture-13>
- Лекция 13, пример слоёв: <https://github.com/MaxHayter/mipt-mts-golang-autumn-2026/tree/master/lectures/lecture-13/01-architecture>
- Лекция 13, «плохой» пример: <https://github.com/MaxHayter/mipt-mts-golang-autumn-2026/tree/master/lectures/lecture-13/0_bad_example>
- Лекция 13, transactional outbox: <https://github.com/MaxHayter/mipt-mts-golang-autumn-2026/tree/master/lectures/lecture-13/02-outbox>
- Лекция 13, saga: <https://github.com/MaxHayter/mipt-mts-golang-autumn-2026/tree/master/lectures/lecture-13/03-saga>
- Лекция 13, retry и circuit breaker: <https://github.com/MaxHayter/mipt-mts-golang-autumn-2026/tree/master/lectures/lecture-13/04-resilience>
- Лекция 13, functional options: <https://github.com/MaxHayter/mipt-mts-golang-autumn-2026/tree/master/lectures/lecture-13/05-options>
- Лекция 13, strategy и decorator: <https://github.com/MaxHayter/mipt-mts-golang-autumn-2026/tree/master/lectures/lecture-13/06-strategy>
- Go Blog. Organizing a Go module: <https://go.dev/doc/modules/layout>
- Go Wiki. Code Review Comments: <https://go.dev/wiki/CodeReviewComments>
- Dave Cheney. Functional options for friendly APIs: <https://dave.cheney.net/2014/10/17/functional-options-for-friendly-apis>
- Martin Fowler. CircuitBreaker: <https://martinfowler.com/bliki/CircuitBreaker.html>
- microservices.io. Saga: <https://microservices.io/patterns/data/saga.html>
- microservices.io. Transactional outbox: <https://microservices.io/patterns/data/transactional-outbox.html>
- `google/wire` — генерация DI-кода: <https://github.com/google/wire>
- `uber-go/fx` — runtime DI и lifecycle: <https://github.com/uber-go/fx>
- Docker Compose. Документация: <https://docs.docker.com/compose/>
- Kubernetes. Pod lifecycle: <https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/>
- GNU Make. Документация: <https://www.gnu.org/software/make/manual/make.html>
- Репозиторий курса: <https://github.com/MaxHayter/mipt-mts-golang-autumn-2026>
