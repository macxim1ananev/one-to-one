# PreRegistrationUser

## Назначение
Сценарий использования в сервисе `user`.

## Входы
- `email`: `String`

## Выходы
- `id`: `Long`
- `email`: `String`
- `password`: `String`
- `name`: `String`
- `surName`: `String`
- `status`: `String`

## Поведение
- вызывает `Users.loadUserByEmail`
- вызывает `UserMapper.toPreRegistrationUserResult`
- вызывает `PreRegistrationUser.getTemporaryPassword`
- вызывает `UserMapper.toEntity`
- вызывает `Users.put`

## Зависимости
- `Interactor` (interface, implements) — сервис `shared`
- `UserMapper` (interface, references) — сервис `user`
- `PreRegistrationUserCommand` (class, imports) — сервис `user`
- `Interactor` (interface, references) — сервис `shared`
- `Users` (interface, references) — сервис `shared`
- `PreRegistrationUserResult` (class, references) — сервис `user`
- `Users` (interface, imports) — сервис `shared`
- `PreRegistrationUserResult` (class, imports) — сервис `user`
- `PreRegistrationUserCommand` (class, references) — сервис `user`
- `UserMapper` (interface, imports) — сервис `user`
- `Interactor` (interface, imports) — сервис `shared`
