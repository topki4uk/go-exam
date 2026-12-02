# 10. Мониторинг и наблюдаемость

Наблюдаемость (observability) отвечает на вопрос «что происходит внутри системы?» без перезапуска и отладчика. Три опоры: метрики, логи и трассировки. На собеседовании проверяют типы метрик, RED/USE, SLO, distributed tracing и корреляцию логов с trace ID.

## 10.1. Три столпа

| Инструмент | Что даёт | Когда использовать |
|------------|----------|-------------------|
| Метрики | числовые агрегаты во времени | алерты, дашборды, тренды |
| Логи | дискретные события с контекстом | разбор инцидента, аудит |
| Трассировки | путь запроса через сервисы | поиск узкого места, каскадные ошибки |

Метрики дешевы для хранения, но не расскажут историю конкретного запроса. Логи подробны, но дороги. Трассировки связывают всё вместе.

## 10.2. Метрики

### Типы (Prometheus)

#### Counter

Монотонно возрастает. Сбрасывается только при рестарте.

```text
http_requests_total{method="GET", route="/users", status="200"} 12345
```

Использование: количество запросов, ошибок, отправленных сообщений. Для скорости берут `rate()`:

```promql
rate(http_requests_total[5m])
```

#### Gauge

Может расти и уменьшаться.

```text
http_in_flight_requests 42
go_goroutines 128
```

Использование: текущее число соединений, размер очереди, температура, память.

#### Histogram

Распределение значений по бакетам.

```text
http_request_duration_seconds_bucket{le="0.1"} 100
http_request_duration_seconds_bucket{le="0.5"} 250
http_request_duration_seconds_bucket{le="+Inf"} 300
http_request_duration_seconds_sum 45.2
http_request_duration_seconds_count 300
```

Позволяет считать квантили на стороне Prometheus:

```promql
histogram_quantile(0.95,
  rate(http_request_duration_seconds_bucket[5m])
)
```

Плюсы: агрегируется между инстансами, можно менять квантили. Минусы: точность зависит от бакетов. Бакеты нужно подбирать под SLA (например, 5ms, 10ms, 25ms, 50ms, 100ms, 250ms, 500ms, 1s, 2.5s, 5s).

#### Summary

Считает квантили на клиенте.

```text
http_request_duration_seconds{quantile="0.95"} 0.42
```

Плюсы: квантили считаются на клиенте и не требуют хранения бакетов. Минусы: квантили приближённые, нельзя агрегировать между инстансами (нельзя сложить p95), дороже. В большинстве случаев histogram лучше.

### Именование и лейблы

- имя — с единицей измерения: `http_request_duration_seconds`;
- counter — с суффиксом `_total`;
- лейблы — только с низкой кардинальностью;
- не кладите в лейблы `user_id`, `request_id`, сырой URL, email;
- путь шаблонизируйте: `/users/{id}`, а не `/users/42`;
- статус — код или класс (`2xx`, `5xx`), но не текст ошибки.

Высокая кардинальность — главный убийца Prometheus: каждый уникальный набор лейблов создаёт отдельную временную серию.

### Go-клиент Prometheus

```go
import (
    "github.com/prometheus/client_golang/prometheus"
    "github.com/prometheus/client_golang/prometheus/promauto"
    "github.com/prometheus/client_golang/prometheus/promhttp"
)

var (
    httpRequests = promauto.NewCounterVec(
        prometheus.CounterOpts{
            Name: "http_requests_total",
            Help: "Total HTTP requests.",
        },
        []string{"method", "route", "status"},
    )

    httpDuration = promauto.NewHistogramVec(
        prometheus.HistogramOpts{
            Name:    "http_request_duration_seconds",
            Help:    "HTTP request duration.",
            Buckets: prometheus.DefBuckets,
        },
        []string{"method", "route"},
    )
)

type statusRecorder struct {
    http.ResponseWriter
    status int
}

func (r *statusRecorder) WriteHeader(code int) {
    r.status = code
    r.ResponseWriter.WriteHeader(code)
}

func metricsMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        start := time.Now()
        rec := &statusRecorder{ResponseWriter: w, status: 200}

        next.ServeHTTP(rec, r)

        route := r.Pattern // шаблон маршрута, не сырой путь
        httpRequests.WithLabelValues(r.Method, route, strconv.Itoa(rec.status)).Inc()
        httpDuration.WithLabelValues(r.Method, route).Observe(time.Since(start).Seconds())
    })
}

func main() {
    http.Handle("/metrics", promhttp.Handler())
}
```

`promauto` регистрирует метрику в default registry. Для тестов удобнее создавать свой registry.

## 10.3. Метрики HTTP-сервера

Базовый набор:

| Метрика | Тип | Зачем |
|---------|-----|-------|
| `http_requests_total` | counter | RPS, error rate |
| `http_request_duration_seconds` | histogram | latency p50/p95/p99 |
| `http_in_flight_requests` | gauge | текущая нагрузка |
| `http_request_size_bytes` | histogram | входящий трафик |
| `http_response_size_bytes` | histogram | исходящий трафик |

### RED

Для request-driven сервисов:

- **Rate** — RPS;
- **Errors** — доля ошибок;
- **Duration** — latency.

```promql
# RPS
sum(rate(http_requests_total[5m])) by (route)

# error rate
sum(rate(http_requests_total{status=~"5.."}[5m]))
/
sum(rate(http_requests_total[5m]))

# p95 latency
histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket[5m])) by (le, route))
```

### USE

Для ресурсов (CPU, память, диск, сеть):

- **Utilization** — загрузка;
- **Saturation** — очередь/перегрузка;
- **Errors** — ошибки.

## 10.4. Трассировка

Distributed tracing показывает путь одного запроса через сервисы.

- **Trace** — весь путь, идентифицируется `trace_id`.
- **Span** — операция внутри trace (HTTP-вызов, запрос в БД, обработка сообщения), имеет `span_id` и `parent_span_id`.
- **Trace ID** передаётся между сервисами через заголовки (W3C Trace Context: `traceparent`).

```text
trace_id=abc123
├── span: POST /orders (order-service)
│   ├── span: INSERT orders (postgres)
│   ├── span: POST /payments (payment-service)
│   │   └── span: charge card
│   └── span: publish order.created (kafka)
```

### OpenTelemetry

OpenTelemetry (OTel) — стандарт API/SDK/протокола для метрик, логов и трассировок.

```go
import (
    "go.opentelemetry.io/otel"
    "go.opentelemetry.io/otel/attribute"
)

tracer := otel.Tracer("user-service")

func (s *Service) GetUser(ctx context.Context, id int64) (*User, error) {
    ctx, span := tracer.Start(ctx, "GetUser")
    defer span.End()

    span.SetAttributes(attribute.Int64("user.id", id))

    u, err := s.repo.Get(ctx, id)
    if err != nil {
        span.RecordError(err)
        return nil, err
    }
    return u, nil
}
```

Экспортёры: OTLP (в Collector/Jaeger/Tempo), Zipkin, stdout.

### Сэмплирование

Трассировать 100% запросов дорого.

- **Head-based**: решение принимается в начале, до обхода сервисов. Просто, но можно потерять редкие ошибки.
- **Tail-based**: решение принимается после завершения trace (в Collector), можно оставлять ошибки и медленные запросы. Дороже по памяти.

### Что инструментировать

- входящие HTTP-запросы;
- исходящие HTTP/gRPC;
- запросы в БД;
- публикацию/чтение сообщений;
- ключевые бизнес-операции.

Не создавайте span на каждую строку кода — это шум и накладные расходы.

## 10.5. Структурированные логи

Логи должны быть машиночитаемыми: JSON с полями, а не склеенная строка.

```go
import "log/slog"

logger := slog.New(slog.NewJSONHandler(os.Stdout, &slog.HandlerOptions{
    Level: slog.LevelInfo,
}))

logger.Info("request completed",
    "method", r.Method,
    "route", r.Pattern,
    "status", status,
    "duration_ms", time.Since(start).Milliseconds(),
    "trace_id", traceID,
)
```

Результат:

```json
{"time":"2026-12-02T10:00:00Z","level":"INFO","msg":"request completed","method":"GET","route":"/users/{id}","status":200,"duration_ms":12,"trace_id":"abc123"}
```

Правила:

- уровни `debug`, `info`, `warn`, `error`;
- `error` — только для ошибок, требующих внимания;
- не логировать пароли, токены, PII, номера карт;
- добавлять `trace_id`/`span_id` для корреляции;
- не логировать каждый чих в горячем цикле;
- использовать sampling для высоконагруженных путей;
- логи писать в stdout/stderr, сбор — на стороне платформы (Loki, ELK, CloudWatch).

### Корреляция

Middleware извлекает `trace_id` из контекста/заголовка и кладёт в логгер:

```go
func loggingMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        traceID := r.Header.Get("X-Request-ID")
        if traceID == "" {
            traceID = newID()
        }

        logger := slog.With("trace_id", traceID)
        ctx := context.WithValue(r.Context(), loggerKey{}, logger)
        next.ServeHTTP(w, r.WithContext(ctx))
    })
}
```

На практике удобнее использовать OTel и `trace.SpanFromContext(ctx).SpanContext().TraceID()`.

## 10.6. SLO, SLI, SLA

- **SLI** (Service Level Indicator) — измеряемая метрика: доля успешных запросов, p95 latency.
- **SLO** (Service Level Objective) — цель по SLI: 99.9% успешных запросов за 30 дней.
- **SLA** (Service Level Agreement) — контракт с последствиями (штрафы, компенсации).

### Error budget

Если SLO = 99.9%, error budget = 0.1% запросов за период. Пока бюджет не исчерпан, можно рисковать (релизы, эксперименты). Когда исчерпан — замораживают изменения и чинят надёжность.

### Алерты

Хороший алерт:

- описывает симптом, важный для пользователя;
- имеет runbook;
- не срабатывает на каждый всплеск;
- имеет порог и окно.

Плохой алерт: «CPU > 80%» без привязки к влиянию. CPU может быть высоким при нормальной работе.

Метод burn rate: сравнивают скорость расходования error budget с допустимой. Многократные окна (1h/5m, 6h/30m) уменьшают ложные срабатывания.

```promql
# Пример: доля 5xx за 5 минут
sum(rate(http_requests_total{status=~"5.."}[5m]))
/
sum(rate(http_requests_total[5m]))
```

## 10.7. Дашборды (Grafana)

Хороший дашборд отвечает на вопросы, а не показывает всё подряд.

- верхний уровень: RPS, error rate, latency, saturation;
- по сервисам/роутам;
- здоровье зависимостей (БД, Redis, брокер);
- бизнес-метрики (заказы, регистрации);
- ссылки на runbook и логи.

Не делайте «стену графиков». Используйте переменные (env, service), аннотации релизов, пороги SLO.

## 10.8. Go runtime метрики

Prometheus-клиент и OTel умеют отдавать:

- `go_goroutines`;
- `go_memstats_*`;
- `go_gc_*`;
- `process_cpu_seconds_total`;
- `process_resident_memory_bytes`.

Они полезны для диагностики, но не заменяют бизнес-метрики. По ним можно заметить утечку горутин, рост GC, нехватку памяти.

## 10.9. Частые ошибки

1. Высокая кардинальность лейблов.
2. Сырой URL в лейбле вместо шаблона.
3. Summary вместо Histogram без причины.
4. Алерты на причины, а не на симптомы.
5. Логи без trace ID.
6. Логи с паролями/токенами.
7. Трассировка 100% запросов в production.
8. Нет таймаутов у экспортёров.
9. Дашборд без SLO и без контекста.
10. Метрики без единиц измерения.

## 10.10. Частые вопросы

1. Чем метрики, логи и трассировки отличаются?
2. Чем Counter отличается от Gauge?
3. Чем Histogram отличается от Summary?
4. Почему высокая кардинальность опасна?
5. Что такое RED и USE?
6. Как считать p95 latency?
7. Что такое trace и span?
8. Как передаётся trace ID между сервисами?
9. Чем head-based sampling отличается от tail-based?
10. Что такое SLI, SLO, SLA?
11. Что такое error budget?
12. Как логировать запросы и не логировать секреты?
13. Зачем нужен OpenTelemetry?

## 10.11. Источники

- Prometheus. Metric types: <https://prometheus.io/docs/concepts/metric_types/>
- Prometheus. Histograms and summaries: <https://prometheus.io/docs/practices/histograms/>
- Prometheus. Instrumentation: <https://prometheus.io/docs/practices/instrumentation/>
- Google SRE Book. Service Level Objectives: <https://sre.google/sre-book/service-level-objectives/>
- OpenTelemetry. Concepts: <https://opentelemetry.io/docs/concepts/>
- OpenTelemetry. Go: <https://opentelemetry.io/docs/languages/go/>
- W3C Trace Context: <https://www.w3.org/TR/trace-context/>
- Grafana. Документация: <https://grafana.com/docs/>
- `log/slog`: <https://pkg.go.dev/log/slog>
- Репозиторий курса: <https://github.com/MaxHayter/mipt-mts-golang-autumn-2026>
