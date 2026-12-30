# getAll

## Назначение
Метод `getAll(Long,int,int,String,String)` класса `QuestionController`.

## Возвращает
`ListView<QuestionView>`

## Поведение
- вызывает `QuestionController.addUserIdCriteria`
- вызывает `CommandBus.execute`

## Зависимости
- `addUserIdCriteria` (method, calls) — сервис `presentation`
- `execute` (method, calls) — сервис `shared`
