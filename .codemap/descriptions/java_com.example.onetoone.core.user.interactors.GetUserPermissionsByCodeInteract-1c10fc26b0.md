# execute

## Назначение
Метод `execute(GetUserPermissionByCodeCommand)` класса `GetUserPermissionsByCode`.

## Возвращает
`UserPermissionResultModel`

## Поведение
- вызывает `UserPermissions.findByCode`
- вызывает `UserPermissionsMapper.toModel`

## Зависимости
- `findByCode` (method, calls) — сервис `shared`
- `toModel` (method, calls) — сервис `user`
