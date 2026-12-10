# 7. Шины данных и брокеры сообщений

Шина данных (message broker) развязывает производителей и потребителей: producer отправляет сообщение, consumer забирает его позже, не зная, кто именно и когда обработает. На собеседовании проверяют гарантии доставки, модель Kafka и паттерны надёжной обработки.

## 7.1. Зачем нужен брокер

- **Асинхронность**: не ждать обработки в HTTP-запросе.
- **Развязка**: producer не знает consumer'ов.
- **Буферизация**: сглаживание пиков.
- **Масштабирование**: несколько consumer'ов делят нагрузку.
- **Надёжность**: сообщение можно сохранить и повторить обработку.
- **Интеграция**: разные сервисы общаются через общий контракт.

Минусы: сложность, eventual consistency, дубликаты, порядок, мониторинг, эксплуатация.

## 7.2. Гарантии доставки

### At-most-once

Сообщение доставляется не более одного раза. Можно потерять, но дубликатов не будет.

- producer отправил и не ждёт подтверждения;
- consumer коммитит offset **до** обработки.

Подходит для метрик, логов, где потеря допустима.

### At-least-once

Сообщение доставляется минимум один раз. Потерь нет, но возможны дубликаты.

- producer ждёт `ack`;
- consumer коммитит offset **после** успешной обработки.

Самый распространённый режим. Требует идемпотентной обработки.

### Exactly-once

Сообщение обрабатывается ровно один раз. Это дорого и обычно возможно только в ограниченном контуре:

- идемпотентный producer + транзакции в Kafka;
- транзакционное чтение (`read_committed`);
- идемпотентный consumer на уровне бизнес-логики.

Важно: «exactly-once delivery» и «exactly-once processing» — разные вещи. Даже если брокер гарантирует отсутствие дублей, побочные эффекты (списание денег, отправка письма) требуют идемпотентности.

Практическое правило: строить систему как **at-least-once + идемпотентная обработка**. Это надёжнее и проще, чем гоняться за exactly-once.

## 7.3. Producer, consumer, consumer group

- **Producer** — отправляет сообщения в топик/очередь.
- **Consumer** — читает и обрабатывает.
- **Consumer group** — группа consumer'ов, которые делят между собой партиции/очередь.

В Kafka:

- одна партиция в группе достаётся только одному consumer'у;
- число consumer'ов в группе больше числа партиций — лишние простаивают;
- при входе/выходе consumer'а происходит rebalance;
- offset коммитится на уровне группы.

```text
Topic orders (3 partitions)
  P0 → consumer A
  P1 → consumer B
  P2 → consumer C

Topic orders (3 partitions)
  P0, P1 → consumer A
  P2     → consumer B
```

## 7.4. Kafka

### Топики и партиции

Топик — логический поток сообщений. Он делится на партиции. Партиция — упорядоченный append-only лог.

```text
orders
 ├── partition 0: [msg0][msg1][msg2]...
 ├── partition 1: [msg3][msg4]...
 └── partition 2: [msg5]...
```

- порядок гарантирован **только внутри партиции**;
- между партициями порядка нет;
- партиция — единица параллелизма;
- каждая партиция реплицируется на несколько брокеров (leader + followers);
- consumer читает только назначенные ему партиции.

### Ключ и партиционирование

Если у сообщения есть ключ, Kafka по умолчанию хеширует его и выбирает партицию. Сообщения с одинаковым ключом попадают в одну партицию и сохраняют порядок.

```go
w := &kafka.Writer{
    Addr:     kafka.TCP("localhost:9092"),
    Topic:    "orders",
    Balancer: &kafka.Hash{},
}

err := w.WriteMessages(ctx, kafka.Message{
    Key:   []byte(order.ID),
    Value: payload,
})
```

Важно: при изменении числа партиций маппинг ключей может измениться, и порядок для ключа между старыми и новыми сообщениями может нарушиться. Увеличивать партиции в работающем топике нужно осознанно.

### Offset

Offset — позиция сообщения в партиции. Consumer хранит, до какого offset он обработал.

- commit **после** обработки → at-least-once;
- commit **до** обработки → at-most-once;
- auto-commit может привести к потере/дублям, если обработка не успела.

```go
r := kafka.NewReader(kafka.ReaderConfig{
    Brokers: []string{"localhost:9092"},
    GroupID: "order-service",
    Topic:   "orders",
})

for {
    m, err := r.ReadMessage(ctx)
    if err != nil {
        break
    }

    if err := process(ctx, m); err != nil {
        // retry / DLQ / не коммитим
        continue
    }

    if err := r.CommitMessages(ctx, m); err != nil {
        return err
    }
}
```

### Репликация и `acks`

- `acks=0` — producer не ждёт подтверждения (быстро, можно потерять);
- `acks=1` — ждёт лидера (потеря при падении лидера до репликации);
- `acks=all` — ждёт все in-sync реплики (надёжно, медленнее).

`min.insync.replicas` задаёт минимальное число реплик для успешной записи.

### Retention и compaction

- Обычный топик хранит сообщения по времени/размеру (`retention.ms`, `retention.bytes`), а не до прочтения.
- Compacted topic хранит последнее значение по ключу; старые версии удаляются. Подходит для «состояния» (например, `user_id → profile`).
- Consumer не удаляет сообщения; он лишь двигает offset.

### Когда Kafka не нужна

- простые очереди задач с малым объёмом;
- нужна сложная маршрутизация по правилам;
- нужна низкая задержка и простая семантика;
- команда не готова эксплуатировать кластер.

Тогда подойдут RabbitMQ, NATS, Redis Streams, SQS и т. п.

## 7.5. Другие брокеры

### RabbitMQ

- **Exchange** принимает сообщение и маршрутизирует в очереди по binding.
- Типы exchange: `direct`, `topic`, `fanout`, `headers`.
- **Queue** хранит сообщения до получения.
- **Ack/Nack**: consumer подтверждает обработку.
- **Prefetch** ограничивает число неподтверждённых сообщений.
- **DLX** (dead-letter exchange) — очередь для «плохих» сообщений.
- **Quorum queues** — реплицируемые очереди для HA.

```text
producer → exchange → binding → queue → consumer
```

RabbitMQ удобен для сложной маршрутизации, RPC-подобных сценариев, приоритетов и отложенных сообщений (через плагины).

### NATS

- лёгкий, быстрый, простой;
- core NATS — at-most-once, без persistence;
- JetStream — persistence, at-least-once, consumer groups, key-value/object store;
- subjects с wildcards (`orders.*`, `orders.>`).

Хорош для низкой задержки, микросервисной связи, edge/IoT.

### Redis Pub/Sub и Streams

- **Pub/Sub** — fire-and-forget, at-most-once, без persistence. Подписчик, который отключился, пропустит сообщения.
- **Streams** — append-only лог с consumer groups, `XACK`, pending entries. Ближе к Kafka, но с другими гарантиями и масштабом.

## 7.6. Паттерны надёжной обработки

### Outbox

Проблема: нужно атомарно обновить БД и отправить сообщение. Если сначала commit, а потом publish — можно упасть между ними; если сначала publish, а потом commit — можно опубликовать событие, которого нет в БД.

Решение: в одной транзакции с бизнес-изменением пишем событие в таблицу `outbox`. Отдельный relay читает outbox и публикует в брокер, затем помечает опубликованным.

```sql
CREATE TABLE outbox (
    id         BIGSERIAL PRIMARY KEY,
    aggregate  TEXT NOT NULL,
    event_type TEXT NOT NULL,
    payload    JSONB NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    published  BOOLEAN NOT NULL DEFAULT false
);
```

Relay (PostgreSQL):

```sql
SELECT *
FROM outbox
WHERE published = false
ORDER BY id
FOR UPDATE SKIP LOCKED
LIMIT 100;
```

`SKIP LOCKED` позволяет нескольким relay-процессам разбирать outbox без блокировки друг друга.

Плюсы: атомарность БД и события. Минусы: задержка публикации, нужна идемпотентность consumer'а, outbox нужно чистить.

### Идемпотентный consumer

Дубликаты неизбежны при at-least-once. Consumer должен уметь обработать одно сообщение несколько раз без побочных эффектов.

Способы:

- уникальный `message_id` + таблица обработанных;
- upsert по бизнес-ключу;
- условные обновления (`UPDATE ... WHERE version = ...`);
- дедупликация в Redis с TTL;
- идемпотентные внешние API (`Idempotency-Key`).

```sql
INSERT INTO processed_messages (message_id)
VALUES ($1)
ON CONFLICT DO NOTHING;
```

Если вставка не произошла — сообщение уже обработано, можно коммитить offset.

### Retry

Повторять обработку нужно с backoff и ограничением попыток.

- экспоненциальная задержка: 1s, 2s, 4s, ...
- jitter, чтобы не было синхронного залпа;
- максимальное число попыток;
- различать временные и постоянные ошибки (валидация, например, не станет успешнее от повтора);
- после исчерпания — DLQ.

### Dead Letter Queue

DLQ — очередь для сообщений, которые не удалось обработать. Позволяет:

- не блокировать основной поток;
- разобраться вручную;
- сохранить сообщение для аудита.

Важно: в DLQ нужно складывать причину ошибки и исходные метаданные, иначе разбираться будет невозможно.

### Saga

Saga — распределённая транзакция через последовательность локальных транзакций и компенсаций.

Пример заказа:

1. Создать заказ.
2. Зарезервировать товар.
3. Списать деньги.
4. Если списание не удалось — отменить резерв и заказ.

Два стиля:

- **Оркестрация**: есть координатор, который вызывает шаги.
- **Хореография**: сервисы слушают события и реагируют.

Сложности: компенсации не всегда возможны, нужна идемпотентность, состояние саги нужно хранить, возможны «застрявшие» саги.

## 7.7. Выбор брокера

| Критерий | Kafka | RabbitMQ | NATS/JetStream | Redis Streams |
|----------|-------|----------|----------------|---------------|
| Модель | лог/партиции | очереди/exchange | subjects/streams | stream |
| Порядок | в партиции | в очереди | в stream | в stream |
| Replay | да (retention) | ограниченно | да | да |
| Маршрутизация | простая | богатая | subject wildcards | простая |
| Exactly-once | транзакции | нет | ограниченно | нет |
| Сложность | высокая | средняя | низкая | низкая |
| Типичный кейс | события, стриминг | задачи, RPC | микросервисы, edge | лёгкие очереди |

## 7.8. Частые вопросы

1. Чем at-most-once отличается от at-least-once?
2. Возможен ли exactly-once в распределённой системе?
3. Почему at-least-once требует идемпотентности?
4. Как Kafka гарантирует порядок?
5. Что такое consumer group и rebalance?
6. Что такое offset и когда его коммитить?
7. Зачем нужны ключи партиционирования?
8. Что произойдёт при увеличении числа партиций?
9. Чем Kafka отличается от RabbitMQ?
10. Что такое outbox и какую проблему он решает?
11. Зачем DLQ?
12. Чем оркестрация саги отличается от хореографии?

## 7.9. Источники

- Apache Kafka. Документация: <https://kafka.apache.org/documentation/>
- Kafka. Design: <https://kafka.apache.org/documentation/#design>
- RabbitMQ. Документация: <https://www.rabbitmq.com/docs>
- NATS. Документация: <https://docs.nats.io/>
- Redis Streams: <https://redis.io/docs/latest/develop/data-types/streams/>
- Microservices.io. Saga: <https://microservices.io/patterns/data/saga.html>
- Microservices.io. Transactional outbox: <https://microservices.io/patterns/data/transactional-outbox.html>
- `segmentio/kafka-go`: <https://github.com/segmentio/kafka-go>
- `watermill` (событийная шина для Go): <https://github.com/ThreeDotsLabs/watermill>
- Практические примеры outbox и saga — лекция 13: <https://github.com/MaxHayter/mipt-mts-golang-autumn-2026/tree/master/lectures/lecture-13>
- Репозиторий курса: <https://github.com/MaxHayter/mipt-mts-golang-autumn-2026>
