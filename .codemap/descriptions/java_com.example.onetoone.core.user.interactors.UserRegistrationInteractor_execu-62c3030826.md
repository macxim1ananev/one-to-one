# execute

## Назначение
Метод `execute(UserRegistrationCommand)` класса `UserRegistration`.

## Возвращает
`UserRegistrationResult`

## Поведение
- вызывает `UserMapper.toEntity`
- вызывает `UserRoles.getSimpleUserRole`
- вызывает `UserMapper.toUserRegistrationResult`
- вызывает `Users.put`

## Зависимости
- `toUserRegistrationResult` (method, calls) — сервис `user`
- `put` (method, calls) — сервис `shared`
- `toEntity` (method, calls) — сервис `user`
- `getSimpleUserRole` (method, calls) — сервис `shared`
