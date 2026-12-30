# CreateFeedbackCommand

## Назначение
`class` `com.example.onetoone.core.feedback.commands.CreateFeedbackCommand` в сервисе `feedback`.

## Поля
- `oneToOneId`: `long`
- `authorId`: `long`
- `recipientId`: `long`
- `questions`: `List<UserAnswerRequest>`
- `message`: `String`

## Зависимости
- `Command` (interface, implements) — сервис `shared`
- `Command` (interface, references) — сервис `shared`
- `Command` (interface, imports) — сервис `shared`
- `UserAnswerRequest` (class, references) — сервис `presentation`
- `UserAnswerRequest` (class, imports) — сервис `presentation`

