# put

## Назначение
Метод `put(User)` класса `UserAdapter`.

## Возвращает
`User`

## Поведение
- вызывает `UserModelMapper.toModel`
- вызывает `UserModelMapper.toEntity`

## Зависимости
- `toModel` (method, calls) — сервис `inrastructure`
- `toEntity` (method, calls) — сервис `inrastructure`
