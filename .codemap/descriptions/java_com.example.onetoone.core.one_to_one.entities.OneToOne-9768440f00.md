# OneToOne

## Назначение
`class` `com.example.onetoone.core.one_to_one.entities.OneToOne` в сервисе `one_to_one`.

## Поля
- `id`: `Long`
- `initiator`: `User`
- `opponent`: `User`
- `technology`: `Technology`
- `dateTime`: `LocalDateTime`
- `level`: `OneToOneLevel`
- `status`: `OneToOneStatus`
- `initiatorFeedback`: `FeedbackStatus`
- `opponentFeedback`: `FeedbackStatus`
- `comment`: `String`

## Методы
- `validate(long)` → `boolean`

## Зависимости
- `User` (entity, references) — сервис `user`
- `OneToOneStatus` (enum, references) — сервис `one_to_one`
- `FeedbackStatus` (enum, references) — сервис `one_to_one`
- `OneToOneLevel` (enum, references) — сервис `one_to_one`
- `Technology` (entity, references) — сервис `technology`
- `ServiceException` (class, references) — сервис `shared`
- `ServiceException` (class, imports) — сервис `shared`
- `User` (entity, imports) — сервис `user`
- `Technology` (entity, imports) — сервис `technology`

