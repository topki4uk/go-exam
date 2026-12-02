# 1. Дженерики

Дженерики (обобщённое программирование) появились в Go 1.18. Они позволяют писать функции и типы, параметризованные другими типами, не теряя статическую проверку типов и не прибегая к `any` с постоянными type assertion.

## 1.1. Какую проблему решают дженерики

До дженериков был выбор из двух неудобств.

### Вариант 1: код под каждый тип

```go
func SumInts(xs []int) int {
    var sum int
    for _, x := range xs {
        sum += x
    }
    return sum
}

func SumFloat64s(xs []float64) float64 {
    var sum float64
    for _, x := range xs {
        sum += x
    }
    return sum
}
```

Копипаста, которую легко рассинхронизировать.

### Вариант 2: `any` и утверждения типов

```go
func Sum(xs []any) any {
    var sum float64
    for _, x := range xs {
        switch v := x.(type) {
        case int:
            sum += float64(v)
        case float64:
            sum += v
        default:
            panic("unsupported type")
        }
    }
    return sum
}
```

Теряется типобезопасность: ошибка выясняется в рантайме, а не при компиляции. Кроме того, `[]int` нельзя передать в `[]any` без копирования.

Дженерики дают третий путь: один код, проверяемый компилятором, с конкретными типами на месте вызова.

```go
func Sum[T int | float64](xs []T) T {
    var sum T
    for _, x := range xs {
        sum += x
    }
    return sum
}

fmt.Println(Sum([]int{1, 2, 3}))       // 6
fmt.Println(Sum([]float64{1.5, 2.5}))  // 4
```

## 1.2. Синтаксис

### Обобщённая функция

```go
func Identity[T any](v T) T {
    return v
}

n := Identity(42)       // T выведен как int
s := Identity("hello")  // T выведен как string
```

`[T any]` — список параметров типа. `T` — имя параметра, `any` — ограничение (constraint). Внутри функции `T` можно использовать как тип.

### Обобщённый тип

```go
type Stack[T any] struct {
    items []T
}

func (s *Stack[T]) Push(v T) {
    s.items = append(s.items, v)
}

func (s *Stack[T]) Pop() (T, bool) {
    var zero T
    if len(s.items) == 0 {
        return zero, false
    }
    v := s.items[len(s.items)-1]
    s.items = s.items[:len(s.items)-1]
    return v, true
}
```

Использование:

```go
var st Stack[string]
st.Push("a")
st.Push("b")
v, ok := st.Pop() // "b", true
```

`var zero T` — корректный способ получить нулевое значение параметра типа.

### Несколько параметров

```go
type Pair[K comparable, V any] struct {
    Key   K
    Value V
}

func Map[T, U any](in []T, f func(T) U) []U {
    out := make([]U, len(in))
    for i, v := range in {
        out[i] = f(v)
    }
    return out
}
```

## 1.3. Ограничения (constraints)

Ограничение описывает, какие типы можно подставить и какие операции над ними разрешены.

### `any`

```go
func Len[T any](s []T) int { return len(s) }
```

`any` — синоним `interface{}`. Разрешены только операции, не зависящие от конкретного типа: присваивание, передача, `len` для срезов/мап/строк и т. п. Нельзя сравнивать через `==`, складывать, вызывать методы (их нет в ограничении).

### `comparable`

```go
func Contains[T comparable](xs []T, target T) bool {
    for _, x := range xs {
        if x == target {
            return true
        }
    }
    return false
}
```

`comparable` разрешает `==` и `!=`. Ему удовлетворяют числа, строки, указатели, каналы, структуры и массивы из сравнимых элементов. Срезы, мапы и функции — нет.

### Объединение типов

```go
type Number interface {
    ~int | ~int8 | ~int16 | ~int32 | ~int64 |
        ~uint | ~uint8 | ~uint16 | ~uint32 | ~uint64 |
        ~float32 | ~float64
}
```

`|` означает «любой из перечисленных». `~` означает «тип с таким underlying type»: под ограничение `~int` подойдёт и `int`, и пользовательский `type UserID int`.

Без `~` подойдёт только сам тип:

```go
type OnlyInt interface{ int }
// type MyInt int не удовлетворит OnlyInt
```

### Встроенные пакеты ограничений

В стандартной библиотеке есть `cmp.Ordered`:

```go
import "cmp"

func Max[T cmp.Ordered](a, b T) T {
    if a > b {
        return a
    }
    return b
}
```

`cmp.Ordered` включает целые, числа с плавающей точкой и строки. Исторически похожий `constraints.Ordered` лежал в `golang.org/x/exp/constraints`; в новом коде лучше `cmp.Ordered`.

### Ограничения с методами

```go
type Stringer interface {
    String() string
}

func Join[T Stringer](xs []T) string {
    var b strings.Builder
    for i, x := range xs {
        if i > 0 {
            b.WriteString(", ")
        }
        b.WriteString(x.String())
    }
    return b.String()
}
```

Ограничение может требовать методы. Это позволяет вызывать их внутри обобщённой функции.

### Вложенные ограничения

Ограничения можно компоновать: один интерфейс может встраивать другой.

```go
type Integer interface {
    ~int | ~int64
}

type Number interface {
    Integer | ~float64
}

func SumNumbers[T Number](xs []T) T {
    var sum T
    for _, x := range xs {
        sum += x
    }
    return sum
}
```

`Number` включает все типы из `Integer` и типы с underlying type `float64`.

Композицию удобно переиспользовать в обобщённых типах:

```go
type NumberSlice[T Number] []T
```

### Ограничение — не обычный интерфейс

Интерфейс с объединением типов или `~` нельзя использовать как тип переменной. Это именно ограничение для параметра типа.

```go
type Numeric interface{ ~int | ~float64 }

var x Numeric // ошибка компиляции
```

Обычные интерфейсы (без type set) можно использовать как значения.

## 1.4. Вывод типов

Компилятор умеет выводить параметры типа из аргументов:

```go
func Map[T, U any](in []T, f func(T) U) []U { /* ... */ }

result := Map([]int{1, 2, 3}, func(x int) string {
    return strconv.Itoa(x)
})
// T = int, U = string
```

Если вывод невозможен, параметры указывают явно:

```go
result := Map[int, string]([]int{1, 2, 3}, strconv.Itoa)
```

Вывод работает не всегда: например, если параметр типа встречается только в возвращаемом значении, его нельзя вывести из аргументов. Тогда нужна явная инстанциация.

```go
func New[T any]() *T { return new(T) }

// p := New() // нельзя вывести T
p := New[int]()
```

## 1.5. Примеры применения

### `Map`, `Filter`, `Reduce`

```go
func Map[T, U any](in []T, f func(T) U) []U {
    out := make([]U, 0, len(in))
    for _, v := range in {
        out = append(out, f(v))
    }
    return out
}

func Filter[T any](in []T, pred func(T) bool) []T {
    out := make([]T, 0, len(in))
    for _, v := range in {
        if pred(v) {
            out = append(out, v)
        }
    }
    return out
}

func Reduce[T, A any](in []T, init A, f func(A, T) A) A {
    acc := init
    for _, v := range in {
        acc = f(acc, v)
    }
    return acc
}
```

### Множество

```go
type Set[T comparable] map[T]struct{}

func (s Set[T]) Add(v T)           { s[v] = struct{}{} }
func (s Set[T]) Has(v T) bool      { _, ok := s[v]; return ok }
func (s Set[T]) Delete(v T)        { delete(s, v) }
func (s Set[T]) Len() int          { return len(s) }
```

`struct{}` не занимает памяти, поэтому это идиоматичный способ хранить множество.

### Типизированный результат

```go
type Result[T any] struct {
    Value T
    Err   error
}

func OK[T any](v T) Result[T] { return Result[T]{Value: v} }
func Fail[T any](err error) Result[T] { return Result[T]{Err: err} }
```

### Обёртка с кешем

```go
type Cache[K comparable, V any] struct {
    mu sync.RWMutex
    m  map[K]V
}

func NewCache[K comparable, V any]() *Cache[K, V] {
    return &Cache[K, V]{m: make(map[K]V)}
}

func (c *Cache[K, V]) Get(k K) (V, bool) {
    c.mu.RLock()
    defer c.mu.RUnlock()
    v, ok := c.m[k]
    return v, ok
}

func (c *Cache[K, V]) Set(k K, v V) {
    c.mu.Lock()
    defer c.mu.Unlock()
    c.m[k] = v
}
```

## 1.6. Ограничения дженериков в Go

### Нельзя объявлять обобщённые методы

Метод не может вводить собственные параметры типа сверх параметров типа приёмника.

```go
type Box[T any] struct{ v T }

// ошибка: методы не могут иметь свои type parameters
// func (b Box[T]) Convert[U any]() U { ... }
```

Обходной путь — свободная функция:

```go
func Convert[T, U any](b Box[T], f func(T) U) U {
    return f(b.v)
}
```

### Нельзя специализировать реализацию под тип

Нет отдельных реализаций для `int` и `string`, как в C++ templates. Один код для всех допустимых типов.

### Не все операции доступны

Нельзя использовать `+`, `<`, `==`, индексирование или обращаться к полям структуры через параметр типа. Доступны только операции, разрешённые ограничением, и методы, перечисленные в ограничении. Привести значение параметра типа к конкретному типу можно через `any` и type assertion/type switch.

```go
func Bad[T any](a, b T) bool {
    return a == b // ошибка: T не comparable
}
```

### Нет перегрузки по типу

Нельзя объявить две функции с одним именем и разными параметрами типа. Имена должны различаться.

### Ограничения не являются типами

Как уже сказано, constraint с `~`/`|` нельзя использовать в объявлении переменной или поля.

### Производительность

Дженерики в Go не создают отдельную копию машинного кода под каждый тип в общем случае: runtime использует общие реализации и словари/стенсилы. Это даёт разумный баланс, но не стоит ждать нулевой стоимости. В горячем коде измеряйте бенчмарками; иногда конкретная необобщённая функция быстрее.

### Сложность

Дженерики — инструмент, а не цель. Если задача решается обычным интерфейсом или конкретным типом, не нужно усложнять. Хорошие кандидаты:

- контейнеры и коллекции (`Stack`, `Set`, `Queue`);
- алгоритмы (`Map`, `Filter`, `Sort` с компаратором);
- типобезопасные обёртки (`Result`, `Optional`, `Cache`);
- утилиты для работы с ключами и значениями.

Плохие кандидаты:

- код, где тип известен и один;
- попытка сделать «универсальную» архитектуру;
- замена интерфейсу, когда важно поведение, а не конкретный тип.

## 1.7. Дженерики и интерфейсы: что выбрать

| Критерий | Дженерики | Интерфейсы |
|----------|-----------|------------|
| Что параметризуем | тип | поведение |
| Проверка | на компиляции | на компиляции + runtime |
| Гетерогенная коллекция | нет (один `T`) | да (`[]Shape`) |
| Операции над значениями | зависят от constraint | только методы интерфейса |
| Динамическая подмена | нет | да |
| Накладные расходы | зависят от реализации | boxing, dynamic dispatch |

Пример: `[]Shape` с разными конкретными типами — это интерфейс. `Stack[int]` и `Stack[string]` — дженерики.

## 1.8. Частые вопросы

1. Зачем нужны дженерики, если есть `any`?
2. Что такое constraint и чем он отличается от обычного интерфейса?
3. Зачем нужен `~` в ограничении?
4. Чем `comparable` отличается от `any`?
5. Можно ли объявить обобщённый метод?
6. Как получить нулевое значение параметра типа?
7. Что такое вывод типов и когда он не работает?
8. Почему `[]int` нельзя передать в функцию с параметром `[]any`?
9. Когда дженерики не нужны?
10. Как дженерики влияют на производительность?

## 1.9. Источники

- Go Blog. An Introduction To Generics: <https://go.dev/blog/intro-generics>
- Go. Tutorial: Getting started with generics: <https://go.dev/doc/tutorial/generics>
- Спецификация Go, Type parameters: <https://go.dev/ref/spec#Type_parameter_declarations>
- A Tour of Go, Generics: <https://go.dev/tour/generics/1>
- Пакет `cmp`: <https://pkg.go.dev/cmp>
- Go 1.18 Release Notes: <https://go.dev/doc/go1.18>
- Репозиторий курса, лекция 2 (дженерики): <https://github.com/MaxHayter/mipt-mts-golang-autumn-2026/tree/master/lectures/lecture-02>
- Домашнее задание №2 (интерфейсы, embedding, бонус с generic-стеком): <https://github.com/MaxHayter/mipt-mts-golang-autumn-2026/tree/master/homeworks/homework-02>
