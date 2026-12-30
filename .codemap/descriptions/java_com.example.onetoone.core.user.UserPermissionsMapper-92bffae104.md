# UserPermissionsMapper

## Назначение
`interface` `com.example.onetoone.core.user.UserPermissionsMapper` в сервисе `user`.

## Методы
- `toModel(UserPermission)` → `UserPermissionResultModel`
- `toModel(List<UserPermission>)` → `List<UserPermissionResultModel>`
- `toModel(Set<UserPermission>)` → `Set<UserPermissionResultModel>`

## Зависимости
- `UserPermissionResultModel` (class, imports) — сервис `user`
- `UserPermissionResultModel` (class, references) — сервис `user`
- `UserPermission` (entity, references) — сервис `user`
- `UserPermission` (entity, imports) — сервис `user`

