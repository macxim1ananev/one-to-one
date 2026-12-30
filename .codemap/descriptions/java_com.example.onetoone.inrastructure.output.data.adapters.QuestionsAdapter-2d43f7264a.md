# QuestionsAdapter

## Назначение
`class` `com.example.onetoone.inrastructure.output.data.adapters.QuestionsAdapter` в сервисе `inrastructure`.

## Поля
- `mapper`: `QuestionsModelMapper`
- `repository`: `QuestionsRepository`

## Методы
- `put(Question)` → `Question`
- `getAllByUserId(long)` → `List<Question>`
- `getAll(ListFilter)` → `EntityList<Question>`
- `getById(long)` → `Optional<Question>`

## Зависимости
- `FilteringAndSortingAdapter` (class, references) — сервис `inrastructure`
- `QuestionsModelMapper` (interface, references) — сервис `inrastructure`
- `ListFilter` (class, imports) — сервис `shared`
- `QuestionModel` (class, references) — сервис `inrastructure`
- `QuestionsRepository` (interface, references) — сервис `inrastructure`
- `Questions` (interface, imports) — сервис `shared`
- `Questions` (interface, references) — сервис `shared`
- `FilteringAndSortingAdapter` (class, inherits) — сервис `inrastructure`
- `Questions` (interface, implements) — сервис `shared`
- `QuestionModel` (class, imports) — сервис `inrastructure`
- `EntityList` (class, imports) — сервис `shared`
- `QuestionsRepository` (interface, imports) — сервис `inrastructure`
- `Question` (entity, imports) — сервис `question`
- `QuestionsModelMapper` (interface, imports) — сервис `inrastructure`
- `FilteringAndSortingAdapter` (class, imports) — сервис `inrastructure`
- `ListFilter` (class, references) — сервис `shared`
- `EntityList` (class, references) — сервис `shared`
- `Question` (entity, references) — сервис `question`

