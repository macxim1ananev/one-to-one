# get

## Назначение
Метод `get(Long)` класса `QuestionController`.

## Возвращает
`QuestionView`

## Поведение
- вызывает `QuestionViewMapper.toView`
- вызывает `CommandBus.execute`

## Зависимости
- `toView` (method, calls) — сервис `presentation`
- `execute` (method, calls) — сервис `shared`
