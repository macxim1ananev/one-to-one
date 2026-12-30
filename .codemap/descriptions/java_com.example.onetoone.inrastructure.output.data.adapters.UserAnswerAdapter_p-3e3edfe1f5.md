# put

## Назначение
Метод `put(UserAnswer)` класса `UserAnswerAdapter`.

## Возвращает
`UserAnswer`

## Поведение
- вызывает `UserAnswerModelMapper.toModel`
- вызывает `UserAnswerModelMapper.toEntity`

## Зависимости
- `toEntity` (method, calls) — сервис `inrastructure`
- `toModel` (method, calls) — сервис `inrastructure`
