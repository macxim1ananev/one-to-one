# prepareData

## Назначение
Метод `prepareData(CreateQuestionCommand)` класса `CreateQuestion`.

## Возвращает
`List<Question>`

## Поведение
- вызывает `Technologies.get`
- вызывает `QuestionMapper.toEntity`

## Зависимости
- `toEntity` (method, calls) — сервис `question`
- `get` (method, calls) — сервис `shared`
