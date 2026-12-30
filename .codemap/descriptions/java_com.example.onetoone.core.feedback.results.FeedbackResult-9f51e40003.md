# FeedbackResult

## Назначение
`class` `com.example.onetoone.core.feedback.results.FeedbackResult` в сервисе `feedback`.

## Поля
- `id`: `Long`
- `oneToOne`: `OneToOneResult`
- `author`: `UserResult`
- `recipient`: `UserResult`
- `userAnswerResults`: `List<UserAnswerRequestModel>`
- `message`: `String`

## Зависимости
- `UserAnswerRequestModel` (class, references) — сервис `feedback`
- `UserResult` (class, references) — сервис `user`
- `OneToOneResult` (class, references) — сервис `one_to_one`
- `OneToOneResult` (class, imports) — сервис `one_to_one`
- `UserResult` (class, imports) — сервис `user`
- `UserAnswerRequestModel` (class, imports) — сервис `feedback`

