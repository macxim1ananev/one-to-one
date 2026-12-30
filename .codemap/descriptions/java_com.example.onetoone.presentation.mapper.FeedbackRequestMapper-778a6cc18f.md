# FeedbackRequestMapper

## Назначение
`interface` `com.example.onetoone.presentation.mapper.FeedbackRequestMapper` в сервисе `presentation`.

## Методы
- `toEntity(UserAnswerRequest)` → `UserAnswer`

## Зависимости
- `UserAnswerRequest` (class, imports) — сервис `presentation`
- `UserAnswer` (entity, references) — сервис `feedback`
- `UserAnswer` (entity, imports) — сервис `feedback`
- `UserAnswerRequest` (class, references) — сервис `presentation`

