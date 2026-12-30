# UserDetailServiceImpl

## Назначение
`class` `com.example.onetoone.config.security.UserDetailServiceImpl` в сервисе `config`.

## Поля
- `users`: `Users`
- `userPermissions`: `UserPermissions`

## Методы
- `loadUserByUsername(String)` → `UserDetails`

## Зависимости
- `User` (entity, imports) — сервис `user`
- `UserPermissions` (interface, references) — сервис `shared`
- `User` (entity, references) — сервис `user`
- `ServiceException` (class, imports) — сервис `shared`
- `ServiceException` (class, references) — сервис `shared`
- `Users` (interface, references) — сервис `shared`
- `Users` (interface, imports) — сервис `shared`
- `UserPermissions` (interface, imports) — сервис `shared`

