# 6. SQL и `database/sql`

Тема охватывает реляционные базы: ACID, транзакции и уровни изоляции, JOIN, агрегаты, индексы, миграции, пул соединений и работу с БД из Go. На собеседовании чаще всего спрашивают про транзакции, индексы, N+1 и `database/sql`.

## 6.1. ACID

| Свойство | Смысл |
|----------|-------|
| **Atomicity** | транзакция выполняется целиком или не выполняется вовсе |
| **Consistency** | транзакция переводит БД из одного корректного состояния в другое, не нарушая ограничений |
| **Isolation** | параллельные транзакции не видят промежуточных результатов друг друга (в мере, заданной уровнем изоляции) |
| **Durability** | после `COMMIT` изменения сохраняются даже при сбое |

ACID — про транзакции. Не путайте с распределёнными транзакциями: в микросервисах атомарность часто достигают через saga/outbox, а не через общий `BEGIN`.

## 6.2. Транзакции и уровни изоляции

### Базовые операции

```sql
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;
-- или ROLLBACK;
```

### Аномалии

| Аномалия | Что происходит |
|----------|----------------|
| Dirty read | транзакция видит незакоммиченные изменения другой |
| Non-repeatable read | повторное чтение той же строки даёт другое значение |
| Phantom read | повторный запрос возвращает новые строки |
| Lost update | два обновления затирают друг друга |
| Write skew | две транзакции читают пересекающиеся данные и пишут так, что нарушается инвариант |

### Уровни изоляции (стандарт SQL)

| Уровень | Dirty read | Non-repeatable read | Phantom read |
|---------|------------|---------------------|--------------|
| Read Uncommitted | возможно | возможно | возможно |
| Read Committed | нет | возможно | возможно |
| Repeatable Read | нет | нет | возможно |
| Serializable | нет | нет | нет |

Это теоретическая таблица. Реальные СУБД реализуют уровни по-своему:

- **PostgreSQL**: `Read Uncommitted` ведёт себя как `Read Committed`; `Repeatable Read` — это snapshot isolation, фантомы не видны, но возможны аномалии сериализации (write skew); `Serializable` использует SSI и может завершать транзакцию ошибкой сериализации.
- **MySQL/InnoDB**: по умолчанию `Repeatable Read`, использует MVCC и next-key locks; фантомы в обычных reads обычно не видны, но детали зависят от запросов и блокировок.

Практический вывод: `Serializable` — самый строгий, но может требовать retry при ошибках сериализации. Для большинства CRUD достаточно `Read Committed`, а инварианты защищают ограничения (constraints) и правильные блокировки.

### Ошибки сериализации

При `Serializable` СУБД может вернуть ошибку вида `could not serialize access due to concurrent update`. Это не баг: транзакцию нужно повторить.

```go
for attempt := 0; attempt < 3; attempt++ {
    err := runTx(ctx, db)
    if err == nil {
        return nil
    }
    if !isSerializationFailure(err) {
        return err
    }
}
return errors.New("transaction failed after retries")
```

## 6.3. JOIN

Пусть есть таблицы:

```sql
CREATE TABLE users (
    id   BIGSERIAL PRIMARY KEY,
    name TEXT NOT NULL
);

CREATE TABLE orders (
    id      BIGSERIAL PRIMARY KEY,
    user_id BIGINT NOT NULL REFERENCES users(id),
    total   NUMERIC(10, 2) NOT NULL
);
```

### INNER JOIN

Только строки, у которых есть совпадение в обеих таблицах.

```sql
SELECT u.name, o.total
FROM users u
INNER JOIN orders o ON o.user_id = u.id;
```

Пользователи без заказов не попадут.

### LEFT JOIN

Все строки левой таблицы + совпадения справа; если совпадений нет — `NULL` справа.

```sql
SELECT u.name, o.total
FROM users u
LEFT JOIN orders o ON o.user_id = u.id;
```

Пользователи без заказов попадут с `o.total = NULL`.

### RIGHT JOIN

Зеркально `LEFT JOIN`: все строки правой таблицы.

```sql
SELECT u.name, o.total
FROM users u
RIGHT JOIN orders o ON o.user_id = u.id;
```

### FULL JOIN

Все строки обеих таблиц; где нет совпадения — `NULL` с одной стороны.

```sql
SELECT u.name, o.total
FROM users u
FULL JOIN orders o ON o.user_id = u.id;
```

### CROSS JOIN

Декартово произведение. Используется редко и осознанно.

```sql
SELECT u.name, o.id
FROM users u
CROSS JOIN orders o;
```

### Полезные приёмы

Найти пользователей без заказов:

```sql
SELECT u.*
FROM users u
LEFT JOIN orders o ON o.user_id = u.id
WHERE o.id IS NULL;
```

Или через `NOT EXISTS`:

```sql
SELECT u.*
FROM users u
WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.user_id = u.id);
```

`NOT IN` с подзапросом опасен, если в подзапросе есть `NULL`: результат может стать пустым. `NOT EXISTS` обычно безопаснее.

## 6.4. Агрегаты, `GROUP BY`, `HAVING`

```sql
SELECT
    u.id,
    u.name,
    COUNT(o.id) AS orders_count,
    COALESCE(SUM(o.total), 0) AS total_spent
FROM users u
LEFT JOIN orders o ON o.user_id = u.id
GROUP BY u.id, u.name
HAVING COUNT(o.id) > 0
ORDER BY total_spent DESC;
```

- `WHERE` фильтрует строки **до** группировки.
- `HAVING` фильтрует группы **после** агрегации.
- В `SELECT` при `GROUP BY` можно выводить только сгруппированные колонки и агрегаты. PostgreSQL это проверяет; MySQL в старых режимах мог разрешать неоднозначные запросы.
- `COUNT(*)` считает строки, `COUNT(column)` — непустые значения, `COUNT(DISTINCT column)` — уникальные.

Агрегаты: `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`, `STRING_AGG`/`GROUP_CONCAT`, `ARRAY_AGG`.

## 6.5. Индексы

Индекс ускоряет поиск и сортировку, но замедляет вставку/обновление/удаление и занимает место.

### B-tree

Самый распространённый тип. Подходит для:

- равенства (`WHERE id = 42`);
- диапазонов (`WHERE created_at > ...`);
- сортировки (`ORDER BY created_at`);
- префиксного поиска (`WHERE name LIKE 'Ada%'`).

```sql
CREATE INDEX idx_users_email ON users (email);
```

### Составной индекс

```sql
CREATE INDEX idx_orders_user_created ON orders (user_id, created_at DESC);
```

Порядок колонок важен. Индекс `(user_id, created_at)` поможет запросу:

```sql
WHERE user_id = 42 ORDER BY created_at DESC
```

Но не поможет (или поможет частично) запросу только по `created_at`. Правило: сначала колонки для равенства, затем для диапазона/сортировки.

### Покрывающий индекс

Если индекс содержит все нужные для запроса колонки, СУБД может не читать таблицу (index-only scan).

```sql
CREATE INDEX idx_users_email_name ON users (email) INCLUDE (name);
```

### Частичный индекс

```sql
CREATE INDEX idx_orders_pending ON orders (created_at)
WHERE status = 'pending';
```

Меньше размер, быстрее обновление, но индекс применим только к запросам с тем же условием.

### Уникальный индекс

```sql
CREATE UNIQUE INDEX idx_users_email_unique ON users (email);
```

Защищает инвариант на уровне БД, а не только приложения. Это важно: конкурентные запросы могут обойти проверку «сначала SELECT, потом INSERT».

### Когда индекс не используется

- функция над колонкой: `WHERE lower(email) = ...` без функционального индекса;
- несовпадение типов;
- низкая селективность (например, `is_active` с 99% `true`);
- маленькая таблица — seq scan дешевле;
- `LIKE '%text'` — нужен trigram/GIN или полнотекстовый поиск.

## 6.6. `EXPLAIN` и оптимизация

```sql
EXPLAIN ANALYZE
SELECT *
FROM orders
WHERE user_id = 42
ORDER BY created_at DESC
LIMIT 10;
```

`EXPLAIN` показывает план, `EXPLAIN ANALYZE` — реально выполняет запрос и добавляет время/строки. В PostgreSQL полезно смотреть:

- `Seq Scan` vs `Index Scan` vs `Index Only Scan`;
- `Nested Loop` vs `Hash Join` vs `Merge Join`;
- оценку стоимости и реальное число строк (сильное расхождение — повод обновить статистику);
- `Buffers`, `Sort`, `Filter`.

Типичные причины медленного запроса:

- нет индекса;
- индекс есть, но не подходит по порядку колонок;
- N+1 запросов из приложения;
- `SELECT *` тянет лишние данные;
- огромный `OFFSET`;
- неявные преобразования типов;
- блокировки.

## 6.7. `database/sql`

`database/sql` — стандартный интерфейс к реляционным БД. Драйвер регистрируется и открывается по имени.

```go
import (
    "database/sql"
    _ "github.com/jackc/pgx/v5/stdlib"
)

db, err := sql.Open("pgx", "postgres://user:pass@localhost:5432/app?sslmode=disable")
if err != nil {
    log.Fatal(err)
}
defer db.Close()

if err := db.PingContext(ctx); err != nil {
    log.Fatal(err)
}
```

`sql.Open` не устанавливает соединение сразу: оно создаётся лениво. Поэтому полезно сделать `PingContext` при старте.

### Запросы

```go
row := db.QueryRowContext(ctx, `SELECT id, name FROM users WHERE id = $1`, id)

var u User
if err := row.Scan(&u.ID, &u.Name); err != nil {
    if errors.Is(err, sql.ErrNoRows) {
        return nil, ErrNotFound
    }
    return nil, err
}
```

```go
rows, err := db.QueryContext(ctx, `SELECT id, name FROM users WHERE active = $1`, true)
if err != nil {
    return nil, err
}
defer rows.Close()

for rows.Next() {
    var u User
    if err := rows.Scan(&u.ID, &u.Name); err != nil {
        return nil, err
    }
    users = append(users, u)
}
if err := rows.Err(); err != nil {
    return nil, err
}
```

Всегда:

- закрывайте `rows`;
- проверяйте `rows.Err()` после цикла;
- передавайте `context`;
- не игнорируйте ошибку `Scan`.

### `NULL` и nullable-типы

```go
var email sql.NullString
err := row.Scan(&email)
if email.Valid {
    fmt.Println(email.String)
}
```

Альтернативы: указатели (`*string`), `sql.Null[T]` в новых версиях, собственные типы.

### Транзакции

```go
tx, err := db.BeginTx(ctx, &sql.TxOptions{
    Isolation: sql.LevelReadCommitted,
    ReadOnly:  false,
})
if err != nil {
    return err
}
defer tx.Rollback() // безопасно после Commit: вернёт ErrTxDone

if _, err := tx.ExecContext(ctx, `UPDATE accounts SET balance = balance - $1 WHERE id = $2`, amount, from); err != nil {
    return err
}
if _, err := tx.ExecContext(ctx, `UPDATE accounts SET balance = balance + $1 WHERE id = $2`, amount, to); err != nil {
    return err
}

return tx.Commit()
```

`defer tx.Rollback()` — идиома: если `Commit` уже прошёл, `Rollback` ничего не сломает.

### Плейсхолдеры

- PostgreSQL: `$1`, `$2`, ...
- MySQL/SQLite: `?`.

```go
db.QueryRow(`SELECT * FROM users WHERE email = $1`, email)
```

Никогда не склеивайте SQL строками с пользовательскими данными — это SQL-инъекция. Имена таблиц и колонок нельзя параметризовать; их берут из whitelist.

### Пул соединений

```go
db.SetMaxOpenConns(25)
db.SetMaxIdleConns(25)
db.SetConnMaxLifetime(30 * time.Minute)
db.SetConnMaxIdleTime(5 * time.Minute)
```

- `MaxOpenConns` — максимум открытых соединений (включая занятые);
- `MaxIdleConns` — сколько свободных держать;
- `ConnMaxLifetime` — максимальное время жизни соединения (полезно при failover/ротации);
- `ConnMaxIdleTime` — сколько соединение может простаивать.

Слишком большой пул может перегрузить БД; слишком маленький — создать очередь. Значение подбирают по нагрузке и лимитам БД.

### Подготовленные выражения

```go
stmt, err := db.PrepareContext(ctx, `SELECT name FROM users WHERE id = $1`)
if err != nil {
    return err
}
defer stmt.Close()

var name string
err = stmt.QueryRowContext(ctx, id).Scan(&name)
```

Драйверы часто кешируют prepared statements автоматически. Явный `Prepare` полезен для многократных вызовов, но нужно следить за закрытием.

## 6.8. `sqlx` и ORM

### `sqlx`

Расширение `database/sql`:

- `StructScan`, `Get`, `Select` — маппинг строк в структуры по тегам `db`;
- `NamedExec` — именованные параметры;
- `In` — расширение `IN (?)`.

```go
type User struct {
    ID   int64  `db:"id"`
    Name string `db:"name"`
}

var users []User
err := db.SelectContext(ctx, &users, `SELECT id, name FROM users WHERE active = $1`, true)
```

Плюсы: меньше boilerplate, контроль над SQL. Минусы: всё ещё нужно писать SQL и следить за соответствием тегов.

### ORM

Популярные: GORM, Ent, Bun, SQLBoiler (генерация).

Плюсы:

- быстрый CRUD;
- миграции/связи;
- меньше SQL для простых случаев.

Минусы:

- сложные запросы всё равно требуют SQL;
- неявные запросы и N+1;
- магия и неожиданные блокировки;
- производительность нужно проверять.

ORM не отменяет понимание SQL. На собеседовании важно уметь объяснить, какой SQL генерируется и где может быть N+1.

## 6.9. N+1

Классическая проблема:

```go
users, _ := getUsers(ctx)
for _, u := range users {
    orders, _ := getOrdersByUserID(ctx, u.ID) // N запросов
    u.Orders = orders
}
```

Один запрос на пользователей + N на заказы. Решения:

- `JOIN` и агрегация;
- `WHERE user_id = ANY($1)` с одним запросом;
- batch loading/DataLoader;
- кеширование.

## 6.10. Миграции

Миграции — версионированные изменения схемы. Инструменты: `golang-migrate`, `goose`, `atlas`, `dbmate`.

```text
migrations/
  000001_create_users.up.sql
  000001_create_users.down.sql
  000002_add_users_email.up.sql
  000002_add_users_email.down.sql
```

Правила:

- миграции идемпотентны по смыслу и применяются по порядку;
- в production избегают долгих блокировок (`ALTER TABLE` на большой таблице);
- обратная совместимость: сначала добавить колонку, потом заполнить, потом переключить код, потом удалить старую;
- down-миграции нужны не всегда, но полезны для локальной разработки;
- схема БД — часть кода, миграции коммитятся.

## 6.11. Частые вопросы

1. Что такое ACID?
2. Чем `Read Committed` отличается от `Repeatable Read`?
3. Что такое phantom read и write skew?
4. Почему PostgreSQL может требовать retry при `Serializable`?
5. Чем `INNER JOIN` отличается от `LEFT JOIN`?
6. Чем `WHERE` отличается от `HAVING`?
7. Зачем нужен составной индекс и важен ли порядок колонок?
8. Когда индекс не используется?
9. Что показывает `EXPLAIN ANALYZE`?
10. Зачем `SetMaxOpenConns` и `SetConnMaxLifetime`?
11. Почему нельзя склеивать SQL строками?
12. Что такое N+1 и как его исправить?
13. Зачем миграции и как делать их безопасно?
14. Чем `sqlx` отличается от ORM?

## 6.12. Источники

- Документация `database/sql`: <https://pkg.go.dev/database/sql>
- Go Wiki. SQL database: <https://go.dev/doc/database/>
- PostgreSQL. Transactions: <https://www.postgresql.org/docs/current/tutorial-transactions.html>
- PostgreSQL. Transaction Isolation: <https://www.postgresql.org/docs/current/transaction-iso.html>
- PostgreSQL. Using EXPLAIN: <https://www.postgresql.org/docs/current/using-explain.html>
- Use The Index, Luke (индексы и SQL): <https://use-the-index-luke.com/>
- `sqlx`: <https://github.com/jmoiron/sqlx>
- `golang-migrate`: <https://github.com/golang-migrate/migrate>
- Репозиторий курса: <https://github.com/MaxHayter/mipt-mts-golang-autumn-2026>
- Домашнее задание №5 (Postgres, `database/sql`): <https://github.com/MaxHayter/mipt-mts-golang-autumn-2026/tree/master/homeworks/homework-05>
