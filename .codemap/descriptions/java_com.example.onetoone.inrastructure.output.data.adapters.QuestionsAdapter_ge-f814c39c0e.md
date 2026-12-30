# getAll

## Назначение
Метод `getAll(ListFilter)` класса `QuestionsAdapter`.

## Возвращает
`EntityList<Question>`

## Поведение
- вызывает `QuestionsRepository.findAll`

## Зависимости
- `findAll` (method, calls) — сервис `inrastructure`
