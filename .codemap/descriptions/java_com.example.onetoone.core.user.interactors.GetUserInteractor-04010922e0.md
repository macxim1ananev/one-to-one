# GetUser

## Назначение
Сценарий использования в сервисе `user`.

## Входы
- `id`: `Long`

## Выходы
- `id`: `Long`
- `email`: `String`
- `password`: `String`
- `name`: `String`
- `surName`: `String`
- `status`: `String`

## Поведение
- вызывает `Users.get`
- вызывает `UserMapper.toResult`

## Зависимости
- `Users` (interface, references) — сервис `shared`
- `GetUserCommand` (class, imports) — сервис `user`
- `UserResult` (class, imports) — сервис `user`
- `Interactor` (interface, references) — сервис `shared`
- `UserMapper` (interface, references) — сервис `user`
- `Interactor` (interface, implements) — сервис `shared`
- `ServiceException` (class, references) — сервис `shared`
- `Interactor` (interface, imports) — сервис `shared`
- `UserMapper` (interface, imports) — сервис `user`
- `Users` (interface, imports) — сервис `shared`
- `UserResult` (class, references) — сервис `user`
- `GetUserCommand` (class, references) — сервис `user`
- `ServiceException` (class, imports) — сервис `shared`
