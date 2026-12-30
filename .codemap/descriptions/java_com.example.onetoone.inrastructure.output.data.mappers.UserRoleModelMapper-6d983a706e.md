# UserRoleModelMapper

## Назначение
`interface` `com.example.onetoone.inrastructure.output.data.mappers.UserRoleModelMapper` в сервисе `inrastructure`.

## Методы
- `toModel(UserRole)` → `UserRoleModel`
- `toEntity(Set<UserRoleModel>)` → `Set<UserRole>`

## Зависимости
- `UserRoleModel` (class, references) — сервис `inrastructure`
- `BaseModelMapper` (interface, inherits) — сервис `inrastructure`
- `BaseModelMapper` (interface, references) — сервис `inrastructure`
- `UserRoleModel` (class, imports) — сервис `inrastructure`
- `UserRole` (entity, imports) — сервис `user`
- `UserRole` (entity, references) — сервис `user`

