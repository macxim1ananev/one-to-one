# UserModelMapper

## Назначение
`interface` `com.example.onetoone.inrastructure.output.data.mappers.UserModelMapper` в сервисе `inrastructure`.

## Методы
- `toModel(User)` → `UserModel`
- `toEntity(UserModel)` → `User`

## Зависимости
- `UserRoleMapper` (mapper, references) — сервис `user`
- `User` (entity, imports) — сервис `user`
- `UserRoleMapper` (mapper, imports) — сервис `user`
- `UserModel` (class, imports) — сервис `inrastructure`
- `UserModel` (class, references) — сервис `inrastructure`
- `User` (entity, references) — сервис `user`

