# addListQuestions

## Назначение
Метод `addListQuestions(Long,CreateQuestionRequest)` класса `QuestionController`.

## Возвращает
`QuestionListView`

## Поведение
- вызывает `QuestionViewMapper.toListView`
- вызывает `CommandBus.execute`

## Зависимости
- `execute` (method, calls) — сервис `shared`
- `toListView` (method, calls) — сервис `presentation`
