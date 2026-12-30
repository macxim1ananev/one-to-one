# put

## Назначение
Метод `put(Question)` класса `QuestionsAdapter`.

## Возвращает
`Question`

## Поведение
- вызывает `QuestionsModelMapper.toEntity`
- вызывает `QuestionsModelMapper.toModel`

## Зависимости
- `toModel` (method, calls) — сервис `inrastructure`
- `toEntity` (method, calls) — сервис `inrastructure`
