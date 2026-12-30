# execute

## Назначение
Метод `execute(DeleteOneToOneCommand)` класса `DeleteOneToOne`.

## Возвращает
`Void`

## Поведение
- вызывает `OneToOnes.get`
- вызывает `OneToOnes.delete`

## Зависимости
- `get` (method, calls) — сервис `shared`
- `delete` (method, calls) — сервис `shared`
