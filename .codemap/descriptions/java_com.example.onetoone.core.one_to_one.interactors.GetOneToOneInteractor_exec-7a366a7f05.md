# execute

## Назначение
Метод `execute(GetOneToOneCommand)` класса `GetOneToOne`.

## Возвращает
`OneToOneResult`

## Поведение
- вызывает `OneToOnes.get`
- вызывает `OneToOneMapper.toResult`

## Зависимости
- `get` (method, calls) — сервис `shared`
- `toResult` (method, calls) — сервис `one_to_one`
