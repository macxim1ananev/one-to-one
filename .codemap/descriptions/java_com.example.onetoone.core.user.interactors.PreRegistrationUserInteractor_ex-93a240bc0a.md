# execute

## Назначение
Метод `execute(PreRegistrationUserCommand)` класса `PreRegistrationUser`.

## Возвращает
`PreRegistrationUserResult`

## Поведение
- вызывает `Users.loadUserByEmail`
- вызывает `UserMapper.toPreRegistrationUserResult`
- вызывает `PreRegistrationUser.getTemporaryPassword`
- вызывает `UserMapper.toEntity`
- вызывает `Users.put`

## Зависимости
- `toEntity` (method, calls) — сервис `user`
- `toPreRegistrationUserResult` (method, calls) — сервис `user`
- `getTemporaryPassword` (method, calls) — сервис `user`
- `put` (method, calls) — сервис `shared`
- `loadUserByEmail` (method, calls) — сервис `shared`
