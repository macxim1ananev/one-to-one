# create

## Назначение
Метод `create(CreateFeedbackRequest)` класса `FeedbackController`.

## Возвращает
`FeedbackView`

## Поведение
- вызывает `FeedbackViewMapper.toView`
- вызывает `CommandBus.execute`

## Зависимости
- `execute` (method, calls) — сервис `shared`
- `toView` (method, calls) — сервис `presentation`
