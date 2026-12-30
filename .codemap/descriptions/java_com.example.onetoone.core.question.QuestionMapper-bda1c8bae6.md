# QuestionMapper

## Назначение
`interface` `com.example.onetoone.core.question.QuestionMapper` в сервисе `question`.

## Методы
- `update(Question,UpdateQuestionCommand)` → `Question`
- `toEntity(QuestionRequest,Technology)` → `Question`
- `toResult(Question)` → `QuestionResult`

## Зависимости
- `Technology` (entity, imports) — сервис `technology`
- `Technology` (entity, references) — сервис `technology`
- `UpdateQuestionCommand` (class, imports) — сервис `question`
- `Question` (entity, imports) — сервис `question`
- `QuestionResult` (class, imports) — сервис `question`
- `QuestionResult` (class, references) — сервис `question`
- `Question` (entity, references) — сервис `question`
- `QuestionRequest` (class, references) — сервис `question`
- `QuestionRequest` (class, imports) — сервис `question`
- `UpdateQuestionCommand` (class, references) — сервис `question`

