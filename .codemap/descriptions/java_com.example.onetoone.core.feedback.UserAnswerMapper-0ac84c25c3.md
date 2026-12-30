# UserAnswerMapper

## Назначение
`interface` `com.example.onetoone.core.feedback.UserAnswerMapper` в сервисе `feedback`.

## Методы
- `toEntity(UserAnswer,Long)` → `UserAnswer`
- `toUserAnswer(UserAnswerRequest)` → `UserAnswer`

## Зависимости
- `UserAnswer` (entity, imports) — сервис `feedback`
- `TechnologyMapper` (interface, references) — сервис `technology`
- `UserAnswerRequest` (class, references) — сервис `presentation`
- `UserAnswerEvent` (class, imports) — сервис `shared`
- `TechnologyMapper` (interface, imports) — сервис `technology`
- `UserAnswerRequest` (class, imports) — сервис `presentation`
- `UserAnswer` (entity, references) — сервис `feedback`

