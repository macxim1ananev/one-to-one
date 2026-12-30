# findByRoleCode

## Назначение
Метод `findByRoleCode(String)` класса `UserPermissionsAdapter`.

## Возвращает
`Set<UserPermission>`

## Поведение
- вызывает `UserPermissionModelMapper.toEntity`
- вызывает `UserPermissionRepository.findByRolesCode`

## Зависимости
- `toEntity` (method, calls) — сервис `inrastructure`
- `findByRolesCode` (method, calls) — сервис `inrastructure`
