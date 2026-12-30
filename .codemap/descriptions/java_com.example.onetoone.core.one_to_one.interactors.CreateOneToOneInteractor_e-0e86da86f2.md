# execute

## Назначение
Метод `execute(CreateOneToOneCommand)` класса `CreateOneToOne`.

## Возвращает
`OneToOneResult`

## Поведение
- вызывает `Technologies.get`
- вызывает `Users.get`
- вызывает `OneToOneMapper.toEntity`
- вызывает `OneToOneMapper.toResult`
- вызывает `OneToOnes.put`

## Зависимости
- `toResult` (method, calls) — сервис `one_to_one`
- `put` (method, calls) — сервис `shared`
- `get` (method, calls) — сервис `shared`
- `toEntity` (method, calls) — сервис `one_to_one`
