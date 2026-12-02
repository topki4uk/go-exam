# План тем для подготовки (расширенная версия)

## 1. Типы данных, дженерики

### Типы данных
- Базовые типы: `bool`, числовые (`int`, `int8`–`int64`, `uint`, `uint8`–`uint64`, `float32/64`, `complex64/128`), `string`, `byte`, `rune`.
- Составные типы: массивы, слайсы, мапы, структуры, указатели, функции, интерфейсы, каналы.
- Внутреннее устройство слайсов: заголовок (указатель на массив, длина, ёмкость), рост capacity, поведение при `append`.
- Внутреннее устройство мапы: хеш-таблица, бакеты, эвакуация, порядок обхода, конкурентный доступ.
- Нулевые значения и их поведение.
- Приведение типов, type assertion, type switch.
- Указатели и семантика значений/ссылок.

### Дженерики
- Зачем нужны дженерики, какие проблемы решают.
- Параметры типов, ограничения (constraints), `any`, `comparable`.
- Обобщённые функции и типы.
- Примеры применения: коллекции, утилиты, обёртки.
- Ограничения дженериков в Go.

## 2. Асинхронная работа

- Горутины: лёгкие потоки, стек, планировщик.
- Каналы: небуферизированные и буферизированные, `capacity > 1`, закрытие, `range`, `select`.
- Примитивы `sync`: `Mutex`, `RWMutex`, `WaitGroup`, `Once`, `Cond`, `Pool`, `Map`.
- `context`: отмена, дедлайны, таймауты, распространение, родительский/дочерний контекст.
- Модель GPM: Goroutine, Processor, Machine, планирование, work stealing.
- Data race, `-race`, атомарные операции (`sync/atomic`).
- Shared memory vs message passing.
- Паттерны: worker pool, fan-in/fan-out, pipeline, semaphore, errgroup.

## 3. Сеть net/http

- Пакет `net/http`: клиент и сервер.
- `http.Client`, `http.Request`, `http.Response`, таймауты, редиректы, cookies.
- `http.Handler`, `http.HandlerFunc`, `ServeMux`, middleware.
- Отмена запроса через `context` (клиент обновил страницу).
- HTTP/1.1 vs HTTP/2, keep-alive, TLS.
- Обработка ошибок, статус-коды.
- Ограничение размера тела, стриминг.

## 4. HTTP разработка

- HTTP методы: GET, POST, PUT, PATCH, DELETE, HEAD, OPTIONS — назначение и примеры использования.
- Идемпотентность и безопасность методов.
- Заголовки, content negotiation, коды ответов.
- CORS: зачем нужен, preflight-запросы, настройка.
- Cookie: назначение, атрибуты (`HttpOnly`, `Secure`, `SameSite`), сессии.
- REST vs RPC vs GraphQL (обзорно).
- Версионирование API, пагинация, фильтрация.
- Валидация входных данных, обработка ошибок API.

## 5. Рефлексия и кодогенерация

- Пакет `reflect`: `Type`, `Value`, `Kind`, теги структур.
- Применение рефлексии: сериализация, ORM, валидация, DI.
- Ограничения и производительность рефлексии.
- Кодогенерация: `go generate`, `stringer`, `mockgen`, `protoc`.
- Генерация по шаблонам (`text/template`, `html/template`).
- Когда рефлексия vs кодогенерация.

## 6. БД, sql/nosql, cache in/out memory

### SQL
- ACID, транзакции, уровни изоляции.
- JOIN (INNER, LEFT, RIGHT, FULL), примеры.
- Агрегатные функции, GROUP BY, HAVING.
- Индексы, EXPLAIN, оптимизация запросов.
- Миграции, пул соединений, `database/sql`, `sqlx`, ORM.

### NoSQL
- Типы NoSQL: key-value, document, column, graph.
- Примеры: Redis, MongoDB, Cassandra.
- Когда выбирать SQL vs NoSQL.

### Кеширование
- In-memory кеш: `sync.Map`, LRU, TTL.
- Внешний кеш: Redis, Memcached.
- Стратегии: cache-aside, write-through, write-behind.
- Инвалидация кеша, cache stampede, TTL.

## 7. Шины данных

- Гарантии доставки: at-most-once, at-least-once, exactly-once.
- Producer / consumer, consumer group.
- Kafka: топики, партиции, offset, порядок сообщений, ключи партиционирования.
- Другие брокеры: RabbitMQ, NATS, Redis Pub/Sub.
- Паттерны: outbox, saga, dead letter queue, retry.

## 8. Микросервисы: rpc, grpc, openapi, swagger

- Синхронное vs асинхронное взаимодействие: плюсы и минусы.
- REST, RPC, gRPC: сравнение, protobuf, streaming в gRPC.
- OpenAPI/Swagger: спецификация, генерация клиентов и серверов.
- Service discovery, load balancing, retries, circuit breaker.
- Контракты между сервисами, версионирование.
- Оркестрация vs хореография.

## 9. Security

- Аутентификация и авторизация: JWT, OAuth2, сессии.
- Хеширование паролей: bcrypt, argon2.
- TLS, HTTPS, сертификаты.
- Защита от OWASP Top 10: SQL-инъекции, XSS, CSRF, SSRF.
- CORS как часть безопасности браузера.
- Секреты в конфигурации, переменные окружения.
- Rate limiting, input validation.

## 10. Тестирование интеграционное, мониторинг

### Тестирование
- Пирамида тестирования: unit → integration → e2e.
- Unit-тесты: когда применяются, table-driven tests, моки.
- Интеграционные тесты: БД, внешние сервисы, testcontainers.
- Функциональные и e2e тесты.
- Тестирование микросервисов: contract testing, consumer-driven contracts.
- Покрытие, `go test`, benchmarks, fuzzing.

### Мониторинг и наблюдаемость
- Метрики: counter, gauge, histogram, summary (Prometheus).
- Метрики HTTP-сервера: RPS, latency, error rate, in-flight requests.
- Трассировка: distributed tracing, OpenTelemetry, span, trace ID.
- Структурированные логи: JSON-логи, уровни, корреляция с trace ID.
- Алертинг, SLO/SLI, dashboards (Grafana).

## 11. Паттерны и архитектура

- Инверсия зависимостей (DIP), SOLID.
- Чистая архитектура: слои, направление зависимостей, какая проблема решается.
- Реализация чистой архитектуры на Go: структура пакетов, интерфейсы, DI.
- Go layout: стандартные раскладки проекта (`cmd`, `internal`, `pkg`).
- Паттерны: repository, service, adapter, factory, decorator, strategy.
- Монолит vs микросервисы: преимущества и недостатки.
- DDD (обзорно), bounded context.
- Docker Compose: назначение, описание сервисов, сети, volumes.
- Graceful shutdown в Go-приложении.
- Makefile: автоматизация сборки, тестов, линтеров.