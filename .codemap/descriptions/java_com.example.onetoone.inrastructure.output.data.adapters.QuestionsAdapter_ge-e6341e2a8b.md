# getAllByUserId

## Назначение
Метод `getAllByUserId(long)` класса `QuestionsAdapter`.

## Возвращает
`List<Question>`

## Поведение
- вызывает `QuestionsRepository.findAllByUserId`

## Зависимости
- `findAllByUserId` (method, calls) — сервис `inrastructure`
