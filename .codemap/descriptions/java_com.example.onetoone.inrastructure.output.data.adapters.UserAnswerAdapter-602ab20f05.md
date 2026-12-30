# UserAnswerAdapter

## Назначение
`class` `com.example.onetoone.inrastructure.output.data.adapters.UserAnswerAdapter` в сервисе `inrastructure`.

## Поля
- `repository`: `UserAnswerRepository`
- `mapper`: `UserAnswerModelMapper`

## Методы
- `put(UserAnswer)` → `UserAnswer`
- `getAllByFeedbackId(Long)` → `List<UserAnswer>`

## Зависимости
- `UserAnswers` (interface, imports) — сервис `shared`
- `UserAnswer` (entity, references) — сервис `feedback`
- `UserAnswerModelMapper` (interface, imports) — сервис `inrastructure`
- `UserAnswer` (entity, imports) — сервис `feedback`
- `UserAnswerRepository` (interface, references) — сервис `inrastructure`
- `UserAnswers` (interface, implements) — сервис `shared`
- `UserAnswerRepository` (interface, imports) — сервис `inrastructure`
- `UserAnswers` (interface, references) — сервис `shared`
- `UserAnswerModelMapper` (interface, references) — сервис `inrastructure`

