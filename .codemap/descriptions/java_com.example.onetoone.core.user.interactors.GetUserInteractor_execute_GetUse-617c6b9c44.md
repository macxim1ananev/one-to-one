# execute

## Назначение
Метод `execute(GetUserCommand)` класса `GetUser`.

## Возвращает
`UserResult`

## Поведение
- вызывает `Users.get`
- вызывает `UserMapper.toResult`

## Зависимости
- `toResult` (method, calls) — сервис `user`
- `get` (method, calls) — сервис `shared`
