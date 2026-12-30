# execute

## Назначение
Метод `execute(AcceptOneToOneCommand)` класса `AcceptOneToOne`.

## Возвращает
`OneToOneResult`

## Поведение
- вызывает `OneToOnes.get`
- вызывает `Users.get`
- вызывает `OneToOneMapper.toResult`
- вызывает `OneToOnes.put`

## Зависимости
- `get` (method, calls) — сервис `shared`
- `put` (method, calls) — сервис `shared`
- `toResult` (method, calls) — сервис `one_to_one`
