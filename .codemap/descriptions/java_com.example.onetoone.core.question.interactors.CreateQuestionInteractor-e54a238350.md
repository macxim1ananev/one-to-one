# CreateQuestion

## Назначение
Сценарий использования в сервисе `question`.

## Входы
- `userId`: `Long`
- `questions`: `List<QuestionRequest>`

## Выходы
- `userId`: `Long`
- `questions`: `List<QuestionResult>`

## Поведение
- вызывает `CreateQuestion.prepareData`

## Зависимости
- `QuestionResult` (class, imports) — сервис `question`
- `Question` (entity, references) — сервис `question`
- `Technologies` (interface, imports) — сервис `shared`
- `QuestionResult` (class, references) — сервис `question`
- `CreateQuestionCommand` (class, references) — сервис `question`
- `ServiceException` (class, references) — сервис `shared`
- `Interactor` (interface, imports) — сервис `shared`
- `QuestionRequest` (class, imports) — сервис `question`
- `ServiceException` (class, imports) — сервис `shared`
- `Interactor` (interface, implements) — сервис `shared`
- `QuestionListResult` (class, references) — сервис `question`
- `QuestionMapper` (interface, imports) — сервис `question`
- `QuestionRequest` (class, references) — сервис `question`
- `Questions` (interface, references) — сервис `shared`
- `CreateQuestionCommand` (class, imports) — сервис `question`
- `QuestionMapper` (interface, references) — сервис `question`
- `Technologies` (interface, references) — сервис `shared`
- `Question` (entity, imports) — сервис `question`
- `Interactor` (interface, references) — сервис `shared`
- `Questions` (interface, imports) — сервис `shared`
- `QuestionListResult` (class, imports) — сервис `question`
