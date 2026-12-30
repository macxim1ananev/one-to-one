# GetQuestion

## Назначение
Сценарий использования в сервисе `question`.

## Входы
- `id`: `Long`

## Выходы
- `id`: `Long`
- `question`: `String`
- `answer`: `String`
- `technology`: `TechnologyResult`
- `userId`: `Long`

## Поведение
- вызывает `Questions.getById`
- вызывает `QuestionMapper.toResult`

## Зависимости
- `Questions` (interface, references) — сервис `shared`
- `ServiceException` (class, references) — сервис `shared`
- `Interactor` (interface, implements) — сервис `shared`
- `QuestionMapper` (interface, imports) — сервис `question`
- `QuestionResult` (class, imports) — сервис `question`
- `GetQuestionCommand` (class, imports) — сервис `question`
- `QuestionMapper` (interface, references) — сервис `question`
- `GetQuestionCommand` (class, references) — сервис `question`
- `Interactor` (interface, references) — сервис `shared`
- `QuestionResult` (class, references) — сервис `question`
- `Interactor` (interface, imports) — сервис `shared`
- `Questions` (interface, imports) — сервис `shared`
- `ServiceException` (class, imports) — сервис `shared`
