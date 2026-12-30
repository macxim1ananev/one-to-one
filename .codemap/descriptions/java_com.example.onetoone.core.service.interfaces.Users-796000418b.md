# Users

## Назначение
`interface` `com.example.onetoone.core.service.interfaces.Users` в сервисе `shared`.

## Методы
- `put(User)` → `User`
- `get(long)` → `Optional<User>`
- `loadUserByEmail(String)` → `Optional<User>`

## Зависимости
- `User` (entity, imports) — сервис `user`
- `User` (entity, references) — сервис `user`

