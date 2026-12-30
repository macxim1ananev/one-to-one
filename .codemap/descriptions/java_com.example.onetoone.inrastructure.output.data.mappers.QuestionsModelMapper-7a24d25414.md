# QuestionsModelMapper

## Назначение
`interface` `com.example.onetoone.inrastructure.output.data.mappers.QuestionsModelMapper` в сервисе `inrastructure`.

## Методы
- `toModel(Question)` → `QuestionModel`
- `toEntity(QuestionModel)` → `Question`

## Зависимости
- `QuestionModel` (class, references) — сервис `inrastructure`
- `Question` (entity, imports) — сервис `question`
- `QuestionModel` (class, imports) — сервис `inrastructure`
- `Question` (entity, references) — сервис `question`

