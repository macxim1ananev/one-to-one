# GetUserRoleByCode

## Назначение
Сценарий использования в сервисе `user`.

## Входы
- `code`: `String`

## Выходы
- `id`: `Long`
- `code`: `String`
- `permissions`: `Set<UserPermissionResultModel>`

## Поведение
- вызывает `UserRoles.findByCode`
- вызывает `UserRoleMapper.toModel`

## Зависимости
- `UserRoles` (interface, references) — сервис `shared`
- `UserRoleResultModel` (class, imports) — сервис `user`
- `ServiceException` (class, imports) — сервис `shared`
- `GetUserRoleByCodeCommand` (class, references) — сервис `user`
- `Interactor` (interface, implements) — сервис `shared`
- `UserRoleMapper` (mapper, imports) — сервис `user`
- `UserRoles` (interface, imports) — сервис `shared`
- `UserRoleMapper` (mapper, references) — сервис `user`
- `Interactor` (interface, imports) — сервис `shared`
- `UserRole` (entity, references) — сервис `user`
- `UserRoleResultModel` (class, references) — сервис `user`
- `GetUserRoleByCodeCommand` (class, imports) — сервис `user`
- `Interactor` (interface, references) — сервис `shared`
- `ServiceException` (class, references) — сервис `shared`
- `UserRole` (entity, imports) — сервис `user`
