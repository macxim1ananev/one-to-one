# FeedbackView

## Назначение
`class` `com.example.onetoone.presentation.view.FeedbackView` в сервисе `presentation`.

## Поля
- `id`: `Long`
- `oneToOneId`: `long`
- `authorId`: `long`
- `recipientId`: `long`
- `questions`: `List<UserAnswerView>`
- `message`: `String`

## Зависимости
- `UserAnswerView` (class, references) — сервис `presentation`

