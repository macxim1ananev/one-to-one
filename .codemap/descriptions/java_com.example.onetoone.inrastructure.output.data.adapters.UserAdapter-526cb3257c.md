# UserAdapter

## Назначение
`class` `com.example.onetoone.inrastructure.output.data.adapters.UserAdapter` в сервисе `inrastructure`.

## Поля
- `repository`: `UserRepository`
- `mapper`: `UserModelMapper`

## Методы
- `put(User)` → `User`
- `get(long)` → `Optional<User>`
- `loadUserByEmail(String)` → `Optional<User>`

## Зависимости
- `Users` (interface, implements) — сервис `shared`
- `User` (entity, imports) — сервис `user`
- `Users` (interface, references) — сервис `shared`
- `Users` (interface, imports) — сервис `shared`
- `UserRepository` (interface, references) — сервис `inrastructure`
- `UserRepository` (interface, imports) — сервис `inrastructure`
- `UserModelMapper` (interface, references) — сервис `inrastructure`
- `UserModelMapper` (interface, imports) — сервис `inrastructure`
- `User` (entity, references) — сервис `user`

