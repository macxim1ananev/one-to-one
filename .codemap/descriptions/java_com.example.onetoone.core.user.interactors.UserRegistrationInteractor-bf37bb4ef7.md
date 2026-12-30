# UserRegistration

## Назначение
Сценарий использования в сервисе `user`.

## Входы
- `telegramUserName`: `String`
- `telegramUserId`: `Long`
- `telegramChatId`: `Long`
- `password`: `String`
- `name`: `String`
- `surName`: `String`

## Выходы
- `id`: `Long`
- `email`: `String`
- `name`: `String`
- `surName`: `String`
- `status`: `String`

## Поведение
- вызывает `UserMapper.toEntity`
- вызывает `UserRoles.getSimpleUserRole`
- вызывает `UserMapper.toUserRegistrationResult`
- вызывает `Users.put`

## Зависимости
- `UserRegistrationResult` (class, references) — сервис `user`
- `UserRoles` (interface, imports) — сервис `shared`
- `UserRegistrationCommand` (class, imports) — сервис `user`
- `UserRegistrationCommand` (class, references) — сервис `user`
- `UserRoles` (interface, references) — сервис `shared`
- `UserRegistrationResult` (class, imports) — сервис `user`
- `ServiceException` (class, imports) — сервис `shared`
- `Interactor` (interface, imports) — сервис `shared`
- `UserMapper` (interface, imports) — сервис `user`
- `Interactor` (interface, implements) — сервис `shared`
- `UserMapper` (interface, references) — сервис `user`
- `Users` (interface, references) — сервис `shared`
- `Users` (interface, imports) — сервис `shared`
- `Interactor` (interface, references) — сервис `shared`
