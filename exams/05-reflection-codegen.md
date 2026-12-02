# 5. Рефлексия и кодогенерация

Рефлексия позволяет программе исследовать типы и значения во время выполнения. Кодогенерация позволяет создать код заранее, на этапе сборки. Обычно это два конкурирующих подхода к одной задаче: «работать с тем, что неизвестно на этапе компиляции».

## 5.1. Пакет `reflect`

### `Type` и `Value`

```go
import "reflect"

var x int = 42

t := reflect.TypeOf(x)   // reflect.Type, описывает тип int
v := reflect.ValueOf(x)  // reflect.Value, содержит значение 42

fmt.Println(t)           // int
fmt.Println(t.Kind())    // int
fmt.Println(v.Int())     // 42
```

- `reflect.Type` — описание типа: имя, kind, поля, методы, размер.
- `reflect.Value` — значение: можно читать, а иногда и менять.
- `Kind` — базовая категория (`Int`, `String`, `Struct`, `Slice`, `Map`, `Ptr`, `Interface`, ...), не зависящая от имени типа.

Важно: `reflect.TypeOf(nil)` возвращает `nil`, а `reflect.ValueOf(nil)` — невалидное `Value`. Проверяйте `IsValid()`.

### Основные методы `Type`

```go
t := reflect.TypeOf(User{})

fmt.Println(t.Name())        // User
fmt.Println(t.PkgPath())     // путь пакета
fmt.Println(t.Kind())        // struct
fmt.Println(t.NumField())    // число полей

for i := 0; i < t.NumField(); i++ {
    f := t.Field(i)
    fmt.Println(f.Name, f.Type, f.Tag)
}
```

Для указателей, срезов, мап и каналов:

```go
t := reflect.TypeOf(&User{})
fmt.Println(t.Kind())        // ptr
fmt.Println(t.Elem())        // User
```

### `Kind` vs `Type`

```go
type MyInt int

t := reflect.TypeOf(MyInt(0))
fmt.Println(t.Name()) // MyInt
fmt.Println(t.Kind()) // int

var x any = MyInt(0)
fmt.Println(x.(MyInt)) // нужно знать конкретный тип
```

`Kind` говорит, как устроено значение. `Type` — конкретный именованный тип. Для `type MyInt int` kind будет `int`, но type — `MyInt`.

### Теги структур

```go
type User struct {
    ID    int    `json:"id" db:"id"`
    Name  string `json:"name" db:"name"`
    Email string `json:"email,omitempty" db:"email"`
}

t := reflect.TypeOf(User{})
f, _ := t.FieldByName("Email")
fmt.Println(f.Tag.Get("json")) // email,omitempty
fmt.Println(f.Tag.Lookup("db")) // email true
```

Тег — просто строка. Её формат (`key:"value"`) разбирает `reflect.StructTag`. Если ключа нет, `Get` вернёт `""`, а `Lookup` — `("", false)`.

### Чтение значений

```go
v := reflect.ValueOf(User{ID: 1, Name: "Ada"})

fmt.Println(v.FieldByName("Name").String()) // Ada
fmt.Println(v.FieldByName("ID").Int())      // 1
```

Но `FieldByName` на неадресуемом значении даёт read-only поле. Для записи нужно передать указатель и вызвать `Elem`.

### Запись значений

```go
u := &User{}
v := reflect.ValueOf(u).Elem() // разыменовываем указатель

name := v.FieldByName("Name")
if name.CanSet() {
    name.SetString("Ada")
}

fmt.Println(u.Name) // Ada
```

`CanSet` истинно, только если значение адресуемо и поле экспортируемое. Неэкспортируемые поля менять нельзя — это защита инкапсуляции.

```go
type user struct {
    name string // неэкспортируемое
}

u := &user{}
v := reflect.ValueOf(u).Elem()
fmt.Println(v.FieldByName("name").CanSet()) // false
```

### Создание значений

```go
t := reflect.TypeOf(0)
v := reflect.New(t) // *int
v.Elem().SetInt(42)
fmt.Println(v.Elem().Interface()) // 42
```

Для срезов:

```go
sliceType := reflect.TypeOf([]int{})
s := reflect.MakeSlice(sliceType, 0, 3)
s = reflect.Append(s, reflect.ValueOf(1))
fmt.Println(s.Interface()) // [1]
```

### Вызов методов

```go
v := reflect.ValueOf(strings.ToUpper)
result := v.Call([]reflect.Value{reflect.ValueOf("go")})
fmt.Println(result[0].String()) // GO
```

Рефлексия не проверяет типы аргументов на этапе компиляции: ошибка приведёт к panic. Поэтому `Call` используют в библиотеках, а не в обычном коде.

### `DeepEqual`

```go
fmt.Println(reflect.DeepEqual([]int{1, 2}, []int{1, 2})) // true
```

`DeepEqual` сравнивает рекурсивно. Он не всегда совпадает с `==` (например, для функций и некоторых интерфейсов), и не стоит использовать его в горячем коде.

## 5.2. Практический пример: заполнение структуры из `map[string]any`

Это упрощённая версия задачи `i2s` из домашнего задания №5. `json.Unmarshal` в `any` даёт `map[string]any`, `[]any`, `float64`, `string`, `bool`.

```go
package main

import (
    "fmt"
    "reflect"
)

func fill(data any, out any) error {
    rv := reflect.ValueOf(out)
    if rv.Kind() != reflect.Ptr || rv.IsNil() {
        return fmt.Errorf("out must be a non-nil pointer")
    }

    return fillValue(data, rv.Elem())
}

func fillValue(data any, dst reflect.Value) error {
    if !dst.CanSet() {
        return fmt.Errorf("cannot set %s", dst.Type())
    }

    switch dst.Kind() {
    case reflect.Struct:
        m, ok := data.(map[string]any)
        if !ok {
            return fmt.Errorf("expected object for %s", dst.Type())
        }
        t := dst.Type()
        for i := 0; i < t.NumField(); i++ {
            field := t.Field(i)
            if field.PkgPath != "" { // неэкспортируемое
                continue
            }
            raw, exists := m[field.Name]
            if !exists {
                continue
            }
            if err := fillValue(raw, dst.Field(i)); err != nil {
                return fmt.Errorf("%s: %w", field.Name, err)
            }
        }
        return nil

    case reflect.Slice:
        items, ok := data.([]any)
        if !ok {
            return fmt.Errorf("expected array for %s", dst.Type())
        }
        out := reflect.MakeSlice(dst.Type(), len(items), len(items))
        for i, item := range items {
            if err := fillValue(item, out.Index(i)); err != nil {
                return fmt.Errorf("[%d]: %w", i, err)
            }
        }
        dst.Set(out)
        return nil

    case reflect.Int, reflect.Int8, reflect.Int16, reflect.Int32, reflect.Int64:
        f, ok := data.(float64)
        if !ok {
            return fmt.Errorf("expected number for %s", dst.Type())
        }
        dst.SetInt(int64(f))
        return nil

    case reflect.String:
        s, ok := data.(string)
        if !ok {
            return fmt.Errorf("expected string for %s", dst.Type())
        }
        dst.SetString(s)
        return nil

    case reflect.Bool:
        b, ok := data.(bool)
        if !ok {
            return fmt.Errorf("expected bool for %s", dst.Type())
        }
        dst.SetBool(b)
        return nil

    default:
        return fmt.Errorf("unsupported type %s", dst.Type())
    }
}
```

Что здесь важно:

- проверка, что `out` — ненулевой указатель;
- `Elem()` для разыменования;
- рекурсивная обработка структур и срезов;
- проверка `CanSet`;
- понятные ошибки вместо паники;
- пропуск неэкспортируемых полей.

## 5.3. Применение рефлексии

Рефлексия почти всегда работает на границе «тип неизвестен заранее»:

- **Сериализация.** `encoding/json` читает теги `json`, обходит поля структуры и преобразует значения. Поэтому `json:"name"` работает без кодогенерации.
- **ORM и маппинг строк.** `sqlx`, GORM и подобные библиотеки по тегам `db`/`gorm` сопоставляют колонки и поля структуры.
- **Валидация.** Библиотеки вроде `go-playground/validator` читают теги (`validate:"required,email"`) и проверяют поля.
- **DI-контейнеры.** Некоторые контейнеры анализируют типы конструкторов и подставляют зависимости; другие (wire) генерируют код.
- **Конфигурация.** `envconfig`/`cleanenv` заполняют структуру из переменных окружения по тегам.

```go
type Config struct {
    Addr string `env:"HTTP_ADDR" default:":8080"`
    DB   string `env:"DATABASE_URL" required:"true"`
}
```

Важно: рефлексию обычно применяют один раз при старте (построение метаданных) и кешируют, а не вызывают на каждом запросе. Именно так устроены быстрые JSON-кодеки и ORM.

## 5.4. Ограничения и опасности рефлексии

1. **Нет статической проверки.** Ошибки в именах полей и типах выявляются в рантайме.
2. **Паники.** `SetInt` на строке, `Call` с неверным числом аргументов, `Elem` на не-указателе — всё это panic.
3. **Неэкспортируемые поля.** Их нельзя менять; иногда нельзя даже читать через `Interface`.
4. **Производительность.** Рефлексия медленнее прямого кода: больше проверок, аллокаций, динамических вызовов.
5. **Сложность.** Код с рефлексией труднее читать и отлаживать.
6. **Оптимизации.** Компилятор не может встроить или специализировать такой код.

Правило: рефлексия уместна в библиотеках, сериализаторах, ORM, DI-контейнерах, валидаторах и конфигураторах — там, где тип неизвестен заранее. В прикладном коде лучше явный код или кодогенерация.

## 5.5. Кодогенерация

Кодогенерация — создание исходников до компиляции. В Go есть встроенная директива `//go:generate`.

```go
//go:generate stringer -type=Status
type Status int

const (
    StatusNew Status = iota
    StatusActive
    StatusDone
)
```

Запуск:

```bash
go generate ./...
```

`go generate` не запускается автоматически при `go build` или `go test`: это осознанное решение. Генерация — отдельный шаг, результат коммитится в репозиторий.

### `stringer`

Генерирует метод `String()` для enum-подобных констант.

```go
//go:generate stringer -type=Status
```

Результат:

```go
func (i Status) String() string {
    switch i {
    case StatusNew:
        return "StatusNew"
    // ...
    }
}
```

### `mockgen`

Генерирует моки по интерфейсам для тестов.

```go
//go:generate mockgen -source=service.go -destination=mocks/service_mock.go -package=mocks
```

Альтернативы: `moq`, `counterfeiter`, ручные моки.

### `protoc`

Генерирует Go-код из `.proto`:

```bash
protoc --go_out=. --go-grpc_out=. user.proto
```

Современный вариант — `buf generate` с плагинами `protoc-gen-go` и `protoc-gen-go-grpc`.

### Генерация через `go/ast` и шаблоны

Генератор — обычная Go-программа, которая:

1. читает исходники (часто через `go/parser` и `go/ast`);
2. находит нужные структуры/интерфейсы;
3. формирует код;
4. форматирует его через `go/format`;
5. записывает файл.

Пример с `text/template`:

```go
const tmpl = `// Code generated by gen; DO NOT EDIT.

package models

type {{.Name}}API struct{}

func (a *{{.Name}}API) Table() string {
    return "{{.Table}}"
}
`

type model struct {
    Name  string
    Table string
}

func generate(w io.Writer, m model) error {
    t, err := template.New("model").Parse(tmpl)
    if err != nil {
        return err
    }
    var buf bytes.Buffer
    if err := t.Execute(&buf, m); err != nil {
        return err
    }
    formatted, err := format.Source(buf.Bytes())
    if err != nil {
        return fmt.Errorf("format: %w\n%s", err, buf.String())
    }
    _, err = w.Write(formatted)
    return err
}
```

Для генерации текстового кода используют `text/template`. Для HTML-шаблонов — `html/template`: он выполняет контекстное экранирование и защищает от XSS. Не подменяйте один другим: `text/template` не экранирует HTML.

Важные правила генератора:

- первая строка — `// Code generated ... DO NOT EDIT.`;
- результат детерминирован (не зависит от порядка мапы);
- код прогнан через `gofmt`/`go/format`;
- генератор не хардкодит имена конкретных моделей;
- сгенерированные файлы коммитятся или генерируются в CI — но не правятся руками;
- ошибки генератора информативны.

### `go:embed`

Не совсем кодогенерация, но родственный механизм: встраивание файлов в бинарник.

```go
import "embed"

//go:embed templates/*.html
var templates embed.FS
```

## 5.6. Рефлексия vs кодогенерация

| Критерий | Рефлексия | Кодогенерация |
|----------|-----------|---------------|
| Когда известен тип | в рантайме | на этапе сборки |
| Скорость | медленнее | как обычный код |
| Типобезопасность | теряется | сохраняется |
| Гибкость | высокая | нужно перегенерировать |
| Сложность | ниже для простых задач | выше, нужен тулинг |
| Ошибки | в рантайме | при генерации/компиляции |
| Размер кода | компактнее | больше файлов |

Практическое правило:

- сериализация/маппинг в библиотеке — рефлексия (но с кешем метаданных);
- ORM/API-клиенты/моки — кодогенерация;
- валидация в приложении — часто явный код или кодогенерация;
- конфиги — рефлексия + теги, если типов немного.

Гибридный подход: рефлексия один раз строит метаданные (поля, теги, индексы), а дальше код работает с кешем. Так поступают `encoding/json`, `sqlx`, многие ORM.

## 5.7. Частые вопросы

1. Чем `reflect.Type` отличается от `reflect.Value`?
2. Что такое `Kind` и чем он отличается от типа?
3. Почему `CanSet` может быть `false`?
4. Как прочитать тег структуры?
5. Почему рефлексия медленная?
6. Когда рефлексия оправдана?
7. Что делает `//go:generate`?
8. Почему `go generate` не запускается при `go build`?
9. Зачем `go/format` в генераторе?
10. Чем codegen лучше рефлексии и когда хуже?
11. Что должно быть в заголовке сгенерированного файла?
12. Как генерировать моки?

## 5.8. Источники

- Go Blog. The Laws of Reflection: <https://go.dev/blog/laws-of-reflection>
- Документация `reflect`: <https://pkg.go.dev/reflect>
- Документация `go/ast`: <https://pkg.go.dev/go/ast>
- Документация `text/template`: <https://pkg.go.dev/text/template>
- Документация `go/format`: <https://pkg.go.dev/go/format>
- Go Blog. Generating code: <https://go.dev/blog/generate>
- `stringer`: <https://pkg.go.dev/golang.org/x/tools/cmd/stringer>
- `mockgen`: <https://pkg.go.dev/go.uber.org/mock/mockgen>
- Protocol Buffers. Go Generated Code: <https://protobuf.dev/reference/go/go-generated/>
- Репозиторий курса, лекция 7: <https://github.com/MaxHayter/mipt-mts-golang-autumn-2026/tree/master/lectures/lecture-07>
- Домашнее задание №5 (i2s и apigen): <https://github.com/MaxHayter/mipt-mts-golang-autumn-2026/tree/master/homeworks/homework-05>
