# UserRoleMapper

## Назначение
`class` `com.example.onetoone.core.user.UserRoleMapper` в сервисе `user`.

## Поля
- `userPermissions`: `UserPermissions`
- `userPermissionsMapper`: `UserPermissionsMapper`

## Методы
- `toModel(UserRole)` → `UserRoleResultModel`
- `getPermissions(String)` → `Set<UserPermissionResultModel>`

## Зависимости
- `UserPermissionsMapper` (interface, references) — сервис `user`
- `UserPermissionResultModel` (class, references) — сервис `user`
- `UserPermissions` (interface, references) — сервис `shared`
- `UserPermissionResultModel` (class, imports) — сервис `user`
- `UserPermissions` (interface, imports) — сервис `shared`
- `UserRoleResultModel` (class, imports) — сервис `user`
- `UserRole` (entity, imports) — сервис `user`
- `UserRoleResultModel` (class, references) — сервис `user`
- `UserRole` (entity, references) — сервис `user`

