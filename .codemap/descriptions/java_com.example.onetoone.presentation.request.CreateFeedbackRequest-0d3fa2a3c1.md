# CreateFeedbackRequest

## Назначение
`class` `com.example.onetoone.presentation.request.CreateFeedbackRequest` в сервисе `presentation`.

## Поля
- `oneToOneId`: `long`
- `authorId`: `long`
- `recipientId`: `long`
- `questions`: `List<UserAnswerRequest>`
- `message`: `String`

## Зависимости
- `UserAnswerRequest` (class, references) — сервис `presentation`

