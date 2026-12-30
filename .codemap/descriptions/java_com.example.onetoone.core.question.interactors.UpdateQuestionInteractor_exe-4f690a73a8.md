# execute

## Назначение
Метод `execute(UpdateQuestionCommand)` класса `UpdateQuestion`.

## Возвращает
`QuestionResult`

## Поведение
- вызывает `Technologies.get`
- вызывает `Questions.getById`
- вызывает `QuestionMapper.toResult`
- вызывает `Questions.put`

## Зависимости
- `toResult` (method, calls) — сервис `question`
- `getById` (method, calls) — сервис `shared`
- `put` (method, calls) — сервис `shared`
- `get` (method, calls) — сервис `shared`
