# UserAnswerEvent

## Назначение
`class` `com.example.onetoone.core.service.events.UserAnswerEvent` в сервисе `shared`.

## Поля
- `userAnswers`: `List<UserAnswer>`
- `user`: `User`

## Методы
- `<init>(List<UserAnswer>,User)`

## Зависимости
- `UserAnswer` (entity, imports) — сервис `feedback`
- `BaseEvent` (class, inherits) — сервис `shared`
- `User` (entity, imports) — сервис `user`
- `User` (entity, references) — сервис `user`
- `UserAnswer` (entity, references) — сервис `feedback`
- `BaseEvent` (class, references) — сервис `shared`

