# UserPermissionModelMapper

## Назначение
`interface` `com.example.onetoone.inrastructure.output.data.mappers.UserPermissionModelMapper` в сервисе `inrastructure`.

## Методы
- `toEntity(UserPermissionModel)` → `UserPermission`
- `toEntity(Set<UserPermissionModel>)` → `Set<UserPermission>`

## Зависимости
- `UserPermissionModel` (class, imports) — сервис `inrastructure`
- `UserPermissionModel` (class, references) — сервис `inrastructure`
- `UserPermission` (entity, references) — сервис `user`
- `UserPermission` (entity, imports) — сервис `user`

