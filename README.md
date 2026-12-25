# logitrack-core

Общий Go-модуль, который подключается при создании каждого нового сервиса. В нём лежат основные реализации, необходимые для работы: конфигурация, логирование, HTTP-сервер, подключение к PostgreSQL и валидация запросов.

## Содержание

- [Установка](#установка)
- [Переменные окружения](#переменные-окружения)
- [Конфигурация](#конфигурация)
- [Валидация запросов](#валидация-запросов)

## Установка

```bash
go get github.com/Wereker/logitrack-core@latest
```

Обновление до последней версии:

```bash
go get -u github.com/Wereker/logitrack-core@latest
```

## Переменные окружения

Пример файла `.env`:

```env
# PostgreSQL config
POSTGRES_HOST=
POSTGRES_PORT=5432
POSTGRES_USER=
POSTGRES_PASSWORD=
POSTGRES_DB=
POSTGRES_TIMEOUT=

# Logger config
LOGGER_LEVEL=DEBUG
LOGGER_FOLDER=

# HTTP server config
HTTP_ADDR=
HTTP_SHUTDOWN_TIMEOUT=30s
```

> Файл `.env` содержит секреты, поэтому добавьте его в `.gitignore`.

## Конфигурация

Для работы с конфигами используется библиотека [envconfig](https://github.com/kelseyhightower/envconfig).

Пример структуры:

```go
type Config struct {
    Level  string `envconfig:"LEVEL"  default:"DEBUG"`
    Folder string `envconfig:"FOLDER" required:"true"`
}
```

Пример загрузки с префиксом `LOGGER` (переменные `LOGGER_LEVEL` и `LOGGER_FOLDER`):

```go
var cfg Config
if err := envconfig.Process("LOGGER", &cfg); err != nil {
    return fmt.Errorf("process logger config: %w", err)
}
```

> `envconfig` читает переменные окружения, но не сам файл `.env`. Загрузите его заранее, например через `env_file` в Docker Compose.

## Валидация запросов

Для валидации request используется библиотека [validator](https://github.com/go-playground/validator).

Пример структуры запроса:

```go
type CreateUserRequest struct {
    FullName    string  `json:"full_name"    validate:"required,min=3,max=100"`
    PhoneNumber *string `json:"phone_number" validate:"omitempty,min=10,max=15,startswith=+"`
}
```

| Поле           | Обязательное | Правила                                 |
|----------------|--------------|-----------------------------------------|
| `full_name`    | да           | от 3 до 100 символов                    |
| `phone_number` | нет          | от 10 до 15 символов, начинается с `+`  |

### Кастомные типы

Для обработки кастомных типов в запросах реализуйте интерфейс:

```go
type validatable interface {
    Validate() error
}
```

Пример реализации:

```go
type Period struct {
    From time.Time `json:"from"`
    To   time.Time `json:"to"`
}

func (p Period) Validate() error {
    if p.To.Before(p.From) {
        return errors.New("`to` must not be before `from`")
    }
    return nil
}
```