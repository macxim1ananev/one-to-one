# Feedback

## Назначение
`class` `com.example.onetoone.core.feedback.entities.Feedback` в сервисе `feedback`.

## Поля
- `id`: `Long`
- `oneToOne`: `OneToOne`
- `author`: `User`
- `recipient`: `User`
- `message`: `String`

## Методы
- `isValid()` → `boolean`

## Зависимости
- `OneToOne` (entity, imports) — сервис `one_to_one`
- `User` (entity, imports) — сервис `user`
- `ServiceException` (class, references) — сервис `shared`
- `ServiceException` (class, imports) — сервис `shared`
- `OneToOne` (entity, references) — сервис `one_to_one`
- `User` (entity, references) — сервис `user`

