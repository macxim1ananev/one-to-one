# UserAnswers

## Назначение
`interface` `com.example.onetoone.core.service.interfaces.UserAnswers` в сервисе `shared`.

## Методы
- `put(UserAnswer)` → `UserAnswer`
- `getAllByFeedbackId(Long)` → `List<UserAnswer>`

## Зависимости
- `UserAnswer` (entity, references) — сервис `feedback`
- `UserAnswer` (entity, imports) — сервис `feedback`

