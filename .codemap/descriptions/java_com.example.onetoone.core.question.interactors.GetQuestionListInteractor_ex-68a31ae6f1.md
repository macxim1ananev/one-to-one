# execute

## Назначение
Метод `execute(GetFilteredAndSortedQuestionListCommand)` класса `GetQuestionList`.

## Возвращает
`ResultModelList<QuestionResult>`

## Поведение
- вызывает `Questions.getAll`

## Зависимости
- `getAll` (method, calls) — сервис `shared`
