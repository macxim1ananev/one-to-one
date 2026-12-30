# UserModel

## Назначение
`class` `com.example.onetoone.inrastructure.output.data.models.UserModel` в сервисе `inrastructure`.

## Поля
- `id`: `Long`
- `email`: `String`
- `password`: `String`
- `name`: `String`
- `surName`: `String`
- `status`: `String`
- `role`: `UserRoleModel`

## Зависимости
- `UserRoleModel` (class, references) — сервис `inrastructure`

