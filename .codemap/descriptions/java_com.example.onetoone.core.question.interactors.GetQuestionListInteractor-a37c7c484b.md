# GetQuestionList

## Назначение
Сценарий использования в сервисе `question`.

## Входы
- —

## Выходы
- `totalItems`: `long`
- `items`: `List<T>`

## Поведение
- вызывает `Questions.getAll`

## Зависимости
- `GetListInteractor` (class, imports) — сервис `shared`
- `GetListInteractor` (class, inherits) — сервис `shared`
- `Questions` (interface, references) — сервис `shared`
- `QuestionMapper` (interface, references) — сервис `question`
- `GetFilteredAndSortedQuestionListCommand` (class, imports) — сервис `question`
- `Interactor` (interface, imports) — сервис `shared`
- `GetFilteredAndSortedQuestionListCommand` (class, references) — сервис `question`
- `Question` (entity, imports) — сервис `question`
- `Interactor` (interface, implements) — сервис `shared`
- `QuestionResult` (class, references) — сервис `question`
- `ResultModelList` (class, imports) — сервис `shared`
- `Interactor` (interface, references) — сервис `shared`
- `ResultModelList` (class, references) — сервис `shared`
- `QuestionMapper` (interface, imports) — сервис `question`
- `QuestionResult` (class, imports) — сервис `question`
- `GetListInteractor` (class, references) — сервис `shared`
- `Questions` (interface, imports) — сервис `shared`
- `Question` (entity, references) — сервис `question`
