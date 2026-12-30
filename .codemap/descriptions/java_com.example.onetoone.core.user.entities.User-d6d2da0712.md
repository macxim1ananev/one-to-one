# User

## Назначение
`class` `com.example.onetoone.core.user.entities.User` в сервисе `user`.

## Поля
- `id`: `Long`
- `email`: `String`
- `password`: `String`
- `name`: `String`
- `surName`: `String`
- `status`: `UserStatus`
- `role`: `UserRole`

## Зависимости
- `UserRole` (entity, references) — сервис `user`
- `UserStatus` (enum, references) — сервис `user`

