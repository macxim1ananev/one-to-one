# QuestionViewMapper

## Назначение
`interface` `com.example.onetoone.presentation.mapper.QuestionViewMapper` в сервисе `presentation`.

## Методы
- `toView(QuestionResult)` → `QuestionView`
- `toListView(QuestionListResult)` → `QuestionListView`

## Зависимости
- `QuestionResult` (class, references) — сервис `question`
- `QuestionResult` (class, imports) — сервис `question`
- `QuestionView` (class, imports) — сервис `presentation`
- `QuestionListResult` (class, references) — сервис `question`
- `QuestionView` (class, references) — сервис `presentation`
- `QuestionListView` (class, imports) — сервис `presentation`
- `QuestionListResult` (class, imports) — сервис `question`
- `QuestionListView` (class, references) — сервис `presentation`

