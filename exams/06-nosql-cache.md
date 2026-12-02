# 6. NoSQL и кеширование

NoSQL — зонтичный термин для баз, которые не используют классическую реляционную модель и SQL как основной язык. Кеширование — отдельный слой, который часто строят на Redis/Memcached или в памяти приложения. На собеседовании важно понимать, когда что выбирать и какие проблемы появляются у кеша.

## 6.1. Типы NoSQL

### Key-value

Хранит пары «ключ → значение». Простейшая модель, очень быстрая.

- **Redis** — in-memory, богатые структуры данных, TTL, persistence, pub/sub, streams.
- **Memcached** — in-memory, только key-value, без persistence и сложных структур.
- **etcd** — распределённый key-value для конфигурации и service discovery.

Когда использовать: кеш, сессии, счётчики, rate limiting, очереди (Redis), конфигурация (etcd).

### Document

Хранит документы (обычно JSON/BSON) с вложенной структурой.

- **MongoDB** — документы, индексы, агрегации, репликация, шардирование.
- **CouchDB** — документы, ревизии, синхронизация.
- **Firestore** — managed document DB.

Когда использовать: гибкая схема, вложенные объекты, контент, каталоги, прототипы. Минусы: денормализация, сложные транзакции между документами, риск дублирования данных.

### Column-family

Хранит данные по колонкам/семействам, оптимизирована под большие объёмы и запись.

- **Cassandra**, **ScyllaDB**, **HBase**.

Модель: партиция определяется partition key, внутри партиции данные сортируются clustering columns. Запросы проектируются под конкретные таблицы; JOIN обычно нет.

Когда использовать: большие распределённые объёмы, высокая запись, временные ряды, события, аналитика. Минусы: жёсткая модель запросов, денормализация, eventual consistency.

### Graph

Хранит узлы и рёбра.

- **Neo4j**, **JanusGraph**.

Когда использовать: социальные графы, рекомендации, маршруты, связи. Минусы: ниша, сложность масштабирования.

## 6.2. SQL vs NoSQL

| Критерий | SQL | NoSQL |
|----------|-----|-------|
| Схема | жёсткая, миграции | гибкая/отсутствует |
| Транзакции | ACID, часто multi-row | зависит от БД; часто ограничены |
| JOIN | полноценные | обычно нет/ограничены |
| Масштабирование | вертикальное, реже шардирование | горизонтальное |
| Консистентность | сильная по умолчанию | настраиваемая/eventual |
| Запросы | декларативный SQL | API/собственный язык |
| Когда выбирать | связи, отчёты, инварианты | объём, гибкость, доступность |

Не существует «лучшей» базы. Выбор зависит от:

- структуры данных и связей;
- требований к консистентности;
- профиля нагрузки (чтение/запись);
- объёма и роста;
- команды и инфраструктуры.

Распространённая ошибка — выбирать NoSQL «потому что модно», а потом руками реализовывать JOIN и транзакции.

### CAP-теорема

В распределённой системе при сетевом разделении нельзя одновременно гарантировать:

- **Consistency** — все узлы видят одинаковые данные;
- **Availability** — каждый запрос получает ответ;
- **Partition tolerance** — система работает при потере связи между узлами.

На практике partition tolerance обязательна для распределённой системы, поэтому выбор идёт между C и A во время разделения. Многие системы дают настраиваемый уровень консистентности (например, Cassandra с `QUORUM`). Не стоит жёстко делить всё на «CP» и «AP» без контекста.

## 6.3. Redis

Redis — in-memory хранилище с богатыми структурами:

| Структура | Пример использования |
|-----------|---------------------|
| String | кеш, счётчик, distributed lock |
| Hash | объект/сессия |
| List | очередь, стек |
| Set | уникальные значения, теги |
| Sorted Set | рейтинги, rate limiting, отложенные задачи |
| Stream | event log, очередь с consumer groups |
| Bitmap/HyperLogLog | аналитика, приблизительный подсчёт |

### TTL и eviction

```redis
SET session:42 '{"user_id":42}' EX 3600
GET session:42
DEL session:42
```

Когда память заканчивается, Redis применяет политику eviction (`noeviction`, `allkeys-lru`, `volatile-lru`, `allkeys-lfu` и др.). Для кеша обычно выбирают LRU/LFU; для хранилища — `noeviction`, чтобы не терять данные незаметно.

### Персистентность

- RDB — периодические снапшоты;
- AOF — журнал операций;
- можно комбинировать.

Redis — быстрый, но не «база без ограничений»: один поток выполняет команды (тяжёлые команды блокируют остальные), память дорогая, а кластер требует внимательного выбора ключей.

### Distributed lock

```redis
SET lock:order:42 <token> NX PX 30000
```

- `NX` — только если ключа нет;
- `PX` — TTL, чтобы lock не остался навсегда;
- token нужен, чтобы удалить lock мог только владелец;
- для сложных случаев есть Redlock, но он спорен; часто достаточно БД-блокировки.

## 6.4. MongoDB и Cassandra кратко

### MongoDB

Документ:

```json
{
  "_id": "42",
  "name": "Ada",
  "address": {"city": "London"},
  "tags": ["admin", "beta"]
}
```

- схема гибкая, но приложение всё равно должно соблюдать контракт;
- индексы по полям, включая вложенные;
- aggregation pipeline для аналитики;
- репликация через replica set;
- шардирование по shard key (выбор ключа критичен);
- транзакции поддерживаются, но не стоит делать всё на них.

### Cassandra

```sql
CREATE TABLE events_by_user (
    user_id UUID,
    created_at TIMESTAMP,
    event_id UUID,
    payload TEXT,
    PRIMARY KEY ((user_id), created_at, event_id)
) WITH CLUSTERING ORDER BY (created_at DESC);
```

- `user_id` — partition key, определяет узел;
- `created_at, event_id` — clustering columns, сортируют внутри партиции;
- запросы должны попадать в одну партицию или использовать вторичные индексы осознанно;
- денормализация — норма;
- consistency level задаётся на запрос (`ONE`, `QUORUM`, `ALL`);
- `QUORUM` для записи и чтения даёт пересечение реплик.

## 6.5. In-memory кеш в Go

### Простая мапа с мьютексом

```go
type Cache[K comparable, V any] struct {
    mu sync.RWMutex
    m  map[K]entry[V]
}

type entry[V any] struct {
    value     V
    expiresAt time.Time
}

func (c *Cache[K, V]) Get(k K) (V, bool) {
    c.mu.RLock()
    e, ok := c.m[k]
    c.mu.RUnlock()

    var zero V
    if !ok || (!e.expiresAt.IsZero() && time.Now().After(e.expiresAt)) {
        return zero, false
    }
    return e.value, true
}
```

Проблемы:

- неограниченный рост;
- нужна очистка просроченных записей;
- нет LRU;
- мьютекс может стать узким местом.

### LRU

LRU удаляет давно не использованные элементы. Классическая реализация — `map` + двусвязный список (`container/list`).

```go
type LRU[K comparable, V any] struct {
    mu       sync.Mutex
    capacity int
    ll       *list.List
    items    map[K]*list.Element
}

type lruItem[K comparable, V any] struct {
    key   K
    value V
}

func NewLRU[K comparable, V any](capacity int) *LRU[K, V] {
    return &LRU[K, V]{
        capacity: capacity,
        ll:       list.New(),
        items:    make(map[K]*list.Element),
    }
}

func (c *LRU[K, V]) Get(k K) (V, bool) {
    c.mu.Lock()
    defer c.mu.Unlock()

    el, ok := c.items[k]
    if !ok {
        var zero V
        return zero, false
    }
    c.ll.MoveToFront(el)
    return el.Value.(*lruItem[K, V]).value, true
}

func (c *LRU[K, V]) Put(k K, v V) {
    c.mu.Lock()
    defer c.mu.Unlock()

    if el, ok := c.items[k]; ok {
        el.Value.(*lruItem[K, V]).value = v
        c.ll.MoveToFront(el)
        return
    }

    el := c.ll.PushFront(&lruItem[K, V]{key: k, value: v})
    c.items[k] = el

    if c.ll.Len() > c.capacity {
        last := c.ll.Back()
        if last != nil {
            c.ll.Remove(last)
            delete(c.items, last.Value.(*lruItem[K, V]).key)
        }
    }
}
```

В production обычно берут готовую библиотеку (`hashicorp/golang-lru`, `dgraph-io/ristretto`, `patrickmn/go-cache`), потому что важны конкурентность, TTL, метрики и защита от cache stampede.

### `sync.Map`

`sync.Map` подходит для кеша с редкими записями и стабильными ключами, но не даёт TTL и eviction. Для полноценного кеша нужна обёртка или библиотека.

## 6.6. Внешний кеш

### Redis vs Memcached

| Критерий | Redis | Memcached |
|----------|-------|-----------|
| Структуры | строки, хеши, списки, sets, zsets, streams | только key-value |
| Persistence | RDB/AOF | нет |
| TTL | да | да |
| Кластер | Redis Cluster | клиентский шардинг |
| Потоки | в основном один поток команд | многопоточный |
| Pub/Sub | да | нет |
| Use case | кеш + структуры + очереди | простой кеш |

### Клиент в Go

```go
import "github.com/redis/go-redis/v9"

rdb := redis.NewClient(&redis.Options{
    Addr:     "localhost:6379",
    Password: "",
    DB:       0,
})

if err := rdb.Set(ctx, "user:42", data, time.Minute).Err(); err != nil {
    return err
}

val, err := rdb.Get(ctx, "user:42").Result()
if errors.Is(err, redis.Nil) {
    // кеш-промах
}
```

## 6.7. Стратегии кеширования

### Cache-aside (lazy loading)

Самый популярный:

1. Приложение ищет данные в кеше.
2. При промахе читает из БД.
3. Кладёт результат в кеш с TTL.

```go
func (s *UserService) Get(ctx context.Context, id int64) (*User, error) {
    key := fmt.Sprintf("user:%d", id)

    if u, ok := s.cache.Get(key); ok {
        return u, nil
    }

    u, err := s.repo.Get(ctx, id)
    if err != nil {
        return nil, err
    }

    s.cache.Set(key, u, 5*time.Minute)
    return u, nil
}
```

Плюсы: просто, кешируется только нужное. Минусы: первый запрос медленный; возможна рассинхронизация при обновлении.

### Read-through

Кеш сам загружает данные из БД при промахе. Приложение работает только с кешем. Требует поддержки со стороны кеша/библиотеки.

### Write-through

Запись идёт в кеш и БД синхронно. Плюс: кеш всегда актуален. Минус: запись медленнее, кеш может содержать данные, которые никто не прочитает.

### Write-behind (write-back)

Запись идёт в кеш, а в БД — асинхронно. Плюс: быстрая запись. Минус: риск потери данных, сложная согласованность.

### Write-around

Запись идёт только в БД, кеш заполняется при чтении. Плюс: кеш не засоряется редкими записями. Минус: чтение после записи может быть медленным.

## 6.8. Инвалидация и согласованность

Кеш — копия данных. Когда данные меняются, копию нужно обновить или удалить.

### TTL

Самый простой способ: данные устаревают через N секунд. Подходит, когда небольшая задержка допустима.

### Явное удаление

```go
func (s *UserService) Update(ctx context.Context, u *User) error {
    if err := s.repo.Update(ctx, u); err != nil {
        return err
    }
    s.cache.Delete(fmt.Sprintf("user:%d", u.ID))
    return nil
}
```

Порядок «сначала БД, потом удалить кеш» обычно безопаснее, чем «сначала кеш, потом БД». Но и он не идеален: между обновлением БД и удалением кеша читатель может положить старое значение обратно. Варианты:

- удалять кеш дважды с задержкой;
- использовать версионирование ключей;
- блокировки на время обновления;
- outbox/CDC для инвалидации.

### Версионирование ключей

```text
user:42:v17
```

При обновлении версия меняется, старый ключ сам вытеснится по TTL. Это удобно, но нужно где-то хранить актуальную версию.

### Проблемы кеша

| Проблема | Суть | Решение |
|----------|------|---------|
| Cache stampede | много запросов одновременно промахнулись и пошли в БД | singleflight, lock, stale-while-revalidate |
| Cache penetration | запросы к несуществующим ключам всегда идут в БД | negative caching, bloom filter, валидация |
| Cache avalanche | массовое истечение TTL или падение кеша | jitter в TTL, circuit breaker, прогрев |
| Hot key | один ключ перегружает один узел | локальный кеш, реплики, шардирование ключа |
| Inconsistency | кеш и БД расходятся | TTL, инвалидация, версии, транзакции/outbox |

### Singleflight против stampede

```go
import "golang.org/x/sync/singleflight"

var group singleflight.Group

func (s *UserService) Get(ctx context.Context, id int64) (*User, error) {
    key := fmt.Sprintf("user:%d", id)

    v, err, _ := group.Do(key, func() (any, error) {
        if u, ok := s.cache.Get(key); ok {
            return u, nil
        }

        u, err := s.repo.Get(ctx, id)
        if err != nil {
            return nil, err
        }
        s.cache.Set(key, u, 5*time.Minute)
        return u, nil
    })
    if err != nil {
        return nil, err
    }
    return v.(*User), nil
}
```

`singleflight` объединяет одновременные вызовы с одним ключом: в БД уйдёт один запрос, остальные получат его результат.

### Negative caching

Если объекта нет, можно закешировать «отсутствие» на короткий TTL, чтобы не бить в БД каждый раз.

```go
s.cache.Set(key, nil, 30*time.Second)
```

Но нужно отличать «нет данных» от «ошибка БД»: ошибки кешировать нельзя.

## 6.9. Частые вопросы

1. Какие типы NoSQL бывают и для чего нужны?
2. Когда выбирать SQL, а когда NoSQL?
3. Что такое CAP-теорема?
4. Чем Redis отличается от Memcached?
5. Зачем TTL и какие политики eviction бывают?
6. Что такое cache-aside?
7. Чем write-through отличается от write-behind?
8. Как инвалидировать кеш?
9. Что такое cache stampede и как с ним бороться?
10. Что такое cache penetration и avalanche?
11. Почему `sync.Map` не всегда подходит для кеша?
12. Как выбрать ключ шардирования в MongoDB/Cassandra?

## 6.10. Источники

- Redis. Документация: <https://redis.io/docs/latest/>
- Redis. Client-side caching: <https://redis.io/docs/latest/develop/clients/client-side-caching/>
- Memcached. Документация: <https://docs.memcached.org/>
- MongoDB. Документация: <https://www.mongodb.com/docs/>
- Apache Cassandra. Документация: <https://cassandra.apache.org/doc/latest/>
- Martin Kleppmann. Designing Data-Intensive Applications (главы про репликацию, партиционирование, консистентность)
- `singleflight`: <https://pkg.go.dev/golang.org/x/sync/singleflight>
- `hashicorp/golang-lru`: <https://github.com/hashicorp/golang-lru>
- `go-redis`: <https://github.com/redis/go-redis>
- Репозиторий курса: <https://github.com/MaxHayter/mipt-mts-golang-autumn-2026>
