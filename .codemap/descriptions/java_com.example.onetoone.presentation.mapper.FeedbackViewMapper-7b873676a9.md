# FeedbackViewMapper

## Назначение
`interface` `com.example.onetoone.presentation.mapper.FeedbackViewMapper` в сервисе `presentation`.

## Методы
- `toView(FeedbackResult)` → `FeedbackView`
- `toUserAnswerView(UserAnswerRequestModel)` → `UserAnswerView`
- `setQuestions(List<UserAnswerRequestModel>)` → `List<UserAnswerView>`

## Зависимости
- `UserAnswerView` (class, references) — сервис `presentation`
- `FeedbackView` (class, imports) — сервис `presentation`
- `UserAnswerRequestModel` (class, imports) — сервис `feedback`
- `FeedbackResult` (class, references) — сервис `feedback`
- `FeedbackResult` (class, imports) — сервис `feedback`
- `TechnologyViewMapper` (interface, references) — сервис `presentation`
- `UserAnswerMapper` (interface, imports) — сервис `feedback`
- `UserAnswerMapper` (interface, references) — сервис `feedback`
- `UserAnswerView` (class, imports) — сервис `presentation`
- `UserAnswerRequestModel` (class, references) — сервис `feedback`
- `FeedbackView` (class, references) — сервис `presentation`

