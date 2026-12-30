# ServiceException

## Назначение
`class` `com.example.onetoone.core.service.error.ServiceException` в сервисе `shared`.

## Поля
- `errorCode`: `int`

## Методы
- `<init>(Exception,)`
- `fromString(Integer)` → `Optional<Exception>`
- `fromCode(Integer)` → `Optional<Exception>`

## Зависимости
- `StaticMessageSource` (class, imports) — сервис `shared`

