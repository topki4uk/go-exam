# Подготовка к экзамену по Go

Материалы разложены по темам программы. Каждый файл можно читать отдельно: внутри есть теория, примеры кода, типичные вопросы и ссылки на источники.

## Оглавление

| № | Тема | Файл |
|---|------|------|
| 1 | Типы данных | [01-types.md](01-types.md) |
| 1 | Дженерики | [01-generics.md](01-generics.md) |
| 2 | Горутины и планировщик | [02-goroutines-scheduler.md](02-goroutines-scheduler.md) |
| 2 | Каналы и пакет `sync` | [02-channels-sync.md](02-channels-sync.md) |
| 2 | `context` и паттерны конкурентности | [02-context-patterns.md](02-context-patterns.md) |
| 3 | Сеть и `net/http` | [03-net-http.md](03-net-http.md) |
| 4 | HTTP-разработка и проектирование API | [04-http-api.md](04-http-api.md) |
| 5 | Рефлексия и кодогенерация | [05-reflection-codegen.md](05-reflection-codegen.md) |
| 6 | SQL и `database/sql` | [06-sql.md](06-sql.md) |
| 6 | NoSQL и кеширование | [06-nosql-cache.md](06-nosql-cache.md) |
| 7 | Шины данных и брокеры сообщений | [07-message-brokers.md](07-message-brokers.md) |
| 8 | Микросервисы: RPC, gRPC, OpenAPI | [08-microservices.md](08-microservices.md) |
| 9 | Безопасность | [09-security.md](09-security.md) |
| 10 | Тестирование | [10-testing.md](10-testing.md) |
| 10 | Мониторинг и наблюдаемость | [10-monitoring.md](10-monitoring.md) |
| 11 | Паттерны и архитектура | [11-architecture.md](11-architecture.md) |

## Как готовиться

1. Прочитайте тему и проговорите определения своими словами — на собеседовании важнее объяснить смысл, чем вспомнить точную формулировку.
2. Для каждой темы ответьте на вопросы в конце файла. Если ответ получается односложным, вернитесь к соответствующему разделу.
3. Связывайте темы с домашними заданиями курса: типы и интерфейсы — ДЗ №2, конкурентность — ДЗ №3, HTTP — ДЗ №4, рефлексия и кодогенерация — ДЗ №5.
4. Не заучивайте детали рантайма, которые меняются от версии к версии. Держите в голове контракт языка и базовую модель, а детали реализации упоминайте как «зависит от версии».

## Связь с материалами курса

- Репозиторий курса: <https://github.com/MaxHayter/mipt-mts-golang-autumn-2026>
- Домашние задания: <https://github.com/MaxHayter/mipt-mts-golang-autumn-2026/tree/master/homeworks>
- Лекции: <https://github.com/MaxHayter/mipt-mts-golang-autumn-2026/tree/master/lectures>

## Полезные общие источники

- Спецификация языка Go: <https://go.dev/ref/spec>
- Effective Go: <https://go.dev/doc/effective_go>
- A Tour of Go: <https://go.dev/tour/>
- Go Blog: <https://go.dev/blog/>
- Go Code Review Comments: <https://go.dev/wiki/CodeReviewComments>
- Официальная документация: <https://go.dev/doc/>

> В материалах намеренно не используются внешние картинки с нестабильными адресами. Схемы лежат в папке [`../images`](../images) и встроены в нужные темы.
