# execute

## Назначение
Метод `execute(GetQuestionCommand)` класса `GetQuestion`.

## Возвращает
`QuestionResult`

## Поведение
- вызывает `Questions.getById`
- вызывает `QuestionMapper.toResult`

## Зависимости
- `getById` (method, calls) — сервис `shared`
- `toResult` (method, calls) — сервис `question`
