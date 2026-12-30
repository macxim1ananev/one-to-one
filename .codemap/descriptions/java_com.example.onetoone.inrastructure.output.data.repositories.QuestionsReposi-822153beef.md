# QuestionsRepository

## Назначение
`interface` `com.example.onetoone.inrastructure.output.data.repositories.QuestionsRepository` в сервисе `inrastructure`.

## Методы
- `findAllByUserId(Long)` → `List<QuestionModel>`
- `findAll(Specification<QuestionModel>,Pageable)` → `Page<QuestionModel>`

## Зависимости
- `QuestionModel` (class, references) — сервис `inrastructure`
- `QuestionModel` (class, imports) — сервис `inrastructure`

