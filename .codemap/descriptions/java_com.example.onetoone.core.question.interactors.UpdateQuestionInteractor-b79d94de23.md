# UpdateQuestion

## Назначение
Сценарий использования в сервисе `question`.

## Входы
- `id`: `Long`
- `question`: `String`
- `answer`: `String`
- `technologyId`: `Long`

## Выходы
- `id`: `Long`
- `question`: `String`
- `answer`: `String`
- `technology`: `TechnologyResult`
- `userId`: `Long`

## Поведение
- вызывает `Technologies.get`
- вызывает `Questions.getById`
- вызывает `QuestionMapper.toResult`
- вызывает `Questions.put`

## Зависимости
- `Technologies` (interface, references) — сервис `shared`
- `UpdateQuestionCommand` (class, imports) — сервис `question`
- `ServiceException` (class, references) — сервис `shared`
- `QuestionMapper` (interface, imports) — сервис `question`
- `Questions` (interface, imports) — сервис `shared`
- `Technologies` (interface, imports) — сервис `shared`
- `Interactor` (interface, implements) — сервис `shared`
- `QuestionResult` (class, references) — сервис `question`
- `Interactor` (interface, references) — сервис `shared`
- `Interactor` (interface, imports) — сервис `shared`
- `QuestionMapper` (interface, references) — сервис `question`
- `ServiceException` (class, imports) — сервис `shared`
- `UpdateQuestionCommand` (class, references) — сервис `question`
- `QuestionResult` (class, imports) — сервис `question`
- `Questions` (interface, references) — сервис `shared`
