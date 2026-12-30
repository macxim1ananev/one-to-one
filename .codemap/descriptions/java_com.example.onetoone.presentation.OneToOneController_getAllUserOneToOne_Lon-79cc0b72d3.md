# getAllUserOneToOne

## Назначение
Метод `getAllUserOneToOne(Long)` класса `OneToOneController`.

## Возвращает
`ListView<OneToOneView>`

## Поведение
- вызывает `CommandBus.execute`

## Зависимости
- `execute` (method, calls) — сервис `shared`
