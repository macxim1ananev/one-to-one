# execute

## Назначение
Метод `execute(CreateUserCommand)` класса `CreateUser`.

## Возвращает
`UserResult`

## Поведение
- вызывает `Users.loadUserByEmail`
- вызывает `UserMapper.toEntity`
- вызывает `UserRoles.getSimpleUserRole`
- вызывает `UserMapper.toResult`
- вызывает `Users.put`

## Зависимости
- `toResult` (method, calls) — сервис `user`
- `put` (method, calls) — сервис `shared`
- `loadUserByEmail` (method, calls) — сервис `shared`
- `toEntity` (method, calls) — сервис `user`
- `getSimpleUserRole` (method, calls) — сервис `shared`
