# execute

## Назначение
Метод `execute(UpdateOneToOneCommand)` класса `UpdateOneToOne`.

## Возвращает
`OneToOneResult`

## Поведение
- вызывает `OneToOnes.get`
- вызывает `Technologies.get`
- вызывает `OneToOneMapper.updateEntity`
- вызывает `OneToOneMapper.toResult`
- вызывает `OneToOnes.put`

## Зависимости
- `updateEntity` (method, calls) — сервис `one_to_one`
- `put` (method, calls) — сервис `shared`
- `get` (method, calls) — сервис `shared`
- `toResult` (method, calls) — сервис `one_to_one`
