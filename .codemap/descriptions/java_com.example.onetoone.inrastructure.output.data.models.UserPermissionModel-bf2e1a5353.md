# UserPermissionModel

## Назначение
`class` `com.example.onetoone.inrastructure.output.data.models.UserPermissionModel` в сервисе `inrastructure`.

## Поля
- `id`: `Long`
- `code`: `String`
- `description`: `String`
- `roles`: `Set<UserRoleModel>`

## Зависимости
- `UserRoleModel` (class, references) — сервис `inrastructure`

