# getPermissions

## Назначение
Метод `getPermissions(String)` класса `UserRoleMapper`.

## Возвращает
`Set<UserPermissionResultModel>`

## Поведение
- вызывает `UserPermissionsMapper.toModel`
- вызывает `UserPermissions.findByRoleCode`

## Зависимости
- `toModel` (method, calls) — сервис `user`
- `findByRoleCode` (method, calls) — сервис `shared`
