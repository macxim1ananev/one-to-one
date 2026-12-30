# put

## Назначение
Метод `put(Feedback)` класса `FeedbacksAdapter`.

## Возвращает
`Feedback`

## Поведение
- вызывает `FeedbackModelMapper.toModel`
- вызывает `FeedbackModelMapper.toEntity`

## Зависимости
- `toModel` (method, calls) — сервис `inrastructure`
- `toEntity` (method, calls) — сервис `inrastructure`
