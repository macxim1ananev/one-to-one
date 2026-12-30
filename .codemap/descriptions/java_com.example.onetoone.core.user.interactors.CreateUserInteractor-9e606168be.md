# CreateUser

## Назначение
Сценарий использования в сервисе `user`.

## Входы
- `email`: `String`
- `password`: `String`
- `name`: `String`
- `surName`: `String`
- 'age': 'int'

## Выходы
- `id`: `Long`
- `email`: `String`
- `password`: `String`
- `name`: `String`
- `surName`: `String`
- `status`: `String`

## Поведение
- вызывает `Users.loadUserByEmail`
- вызывает `UserMapper.toEntity`
- вызывает `UserRoles.getSimpleUserRole`
- вызывает `UserMapper.toResult`
- вызывает `Users.put`

## Зависимости
- `CreateUserCommand` (class, imports) — сервис `user`
- `UserRoles` (interface, references) — сервис `shared`
- `Users` (interface, imports) — сервис `shared`
- `Interactor` (interface, implements) — сервис `shared`
- `Users` (interface, references) — сервис `shared`
- `UserMapper` (interface, references) — сервис `user`
- `CreateUserCommand` (class, references) — сервис `user`
- `UserRoles` (interface, imports) — сервис `shared`
- `UserMapper` (interface, imports) — сервис `user`
- `ServiceException` (class, imports) — сервис `shared`
- `Interactor` (interface, imports) — сервис `shared`
- `Interactor` (interface, references) — сервис `shared`
- `UserResult` (class, imports) — сервис `user`
- `UserResult` (class, references) — сервис `user`
- `ServiceException` (class, references) — сервис `shared`
