# CreateQuestionCommand

## Назначение
`class` `com.example.onetoone.core.question.commands.CreateQuestionCommand` в сервисе `question`.

## Поля
- `userId`: `Long`
- `questions`: `List<QuestionRequest>`

## Зависимости
- `Command` (interface, references) — сервис `shared`
- `QuestionRequest` (class, references) — сервис `question`
- `Command` (interface, implements) — сервис `shared`
- `Command` (interface, imports) — сервис `shared`

