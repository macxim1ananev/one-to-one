# execute

## Назначение
Метод `execute(CloseOneToOneCommand)` класса `CloseOneToOne`.

## Возвращает
`OneToOneResult`

## Поведение
- вызывает `OneToOnes.get`
- вызывает `OneToOneMapper.toResult`
- вызывает `OneToOnes.put`

## Зависимости
- `toResult` (method, calls) — сервис `one_to_one`
- `get` (method, calls) — сервис `shared`
- `put` (method, calls) — сервис `shared`
