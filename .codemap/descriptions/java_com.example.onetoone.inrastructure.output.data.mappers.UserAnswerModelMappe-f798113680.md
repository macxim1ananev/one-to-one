# UserAnswerModelMapper

## Назначение
`interface` `com.example.onetoone.inrastructure.output.data.mappers.UserAnswerModelMapper` в сервисе `inrastructure`.

## Методы
- `toEntity(UserAnswerModel)` → `UserAnswer`
- `toModel(UserAnswer)` → `UserAnswerModel`

## Зависимости
- `UserAnswerModel` (class, imports) — сервис `inrastructure`
- `UserAnswer` (entity, references) — сервис `feedback`
- `UserAnswerModel` (class, references) — сервис `inrastructure`
- `UserAnswer` (entity, imports) — сервис `feedback`

