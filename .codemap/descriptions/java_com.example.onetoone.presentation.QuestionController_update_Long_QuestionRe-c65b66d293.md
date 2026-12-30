# update

## Назначение
Метод `update(Long,QuestionRequest)` класса `QuestionController`.

## Возвращает
`QuestionView`

## Поведение
- вызывает `QuestionViewMapper.toView`
- вызывает `CommandBus.execute`

## Зависимости
- `execute` (method, calls) — сервис `shared`
- `toView` (method, calls) — сервис `presentation`
