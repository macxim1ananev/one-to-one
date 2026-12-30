# GetUserPermissionsByCode

## Назначение
Сценарий использования в сервисе `user`.

## Входы
- `code`: `String`

## Выходы
- `id`: `Long`
- `code`: `String`
- `description`: `String`

## Поведение
- вызывает `UserPermissions.findByCode`
- вызывает `UserPermissionsMapper.toModel`

## Зависимости
- `UserPermission` (entity, imports) — сервис `user`
- `Interactor` (interface, implements) — сервис `shared`
- `GetUserPermissionByCodeCommand` (class, imports) — сервис `user`
- `Interactor` (interface, imports) — сервис `shared`
- `UserPermission` (entity, references) — сервис `user`
- `UserPermissionResultModel` (class, imports) — сервис `user`
- `UserPermissionResultModel` (class, references) — сервис `user`
- `UserPermissionsMapper` (interface, imports) — сервис `user`
- `UserPermissions` (interface, imports) — сервис `shared`
- `ServiceException` (class, imports) — сервис `shared`
- `ServiceException` (class, references) — сервис `shared`
- `UserPermissions` (interface, references) — сервис `shared`
- `GetUserPermissionByCodeCommand` (class, references) — сервис `user`
- `Interactor` (interface, references) — сервис `shared`
- `UserPermissionsMapper` (interface, references) — сервис `user`
