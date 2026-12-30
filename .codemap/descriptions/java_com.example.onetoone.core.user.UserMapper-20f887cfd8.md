# UserMapper

## Назначение
`interface` `com.example.onetoone.core.user.UserMapper` в сервисе `user`.

## Методы
- `toEntity(CreateUserCommand)` → `User`
- `toResult(User)` → `UserResult`
- `toUserRegistrationResult(User)` → `UserRegistrationResult`
- `toEntity(PreRegistrationUserCommand)` → `User`
- `toPreRegistrationUserResult(User)` → `PreRegistrationUserResult`
- `toEntity(UserRegistrationCommand)` → `User`

## Зависимости
- `CreateUserCommand` (class, imports) — сервис `user`
- `UserStatus` (enum, references) — сервис `user`
- `PreRegistrationUserResult` (class, imports) — сервис `user`
- `UserRegistrationResult` (class, imports) — сервис `user`
- `CreateUserCommand` (class, references) — сервис `user`
- `User` (entity, imports) — сервис `user`
- `UserRegistrationCommand` (class, imports) — сервис `user`
- `User` (entity, references) — сервис `user`
- `UserStatus` (enum, imports) — сервис `user`
- `UserResult` (class, imports) — сервис `user`
- `PreRegistrationUserCommand` (class, imports) — сервис `user`
- `UserRegistrationResult` (class, references) — сервис `user`
- `PreRegistrationUserResult` (class, references) — сервис `user`
- `UserResult` (class, references) — сервис `user`
- `PreRegistrationUserCommand` (class, references) — сервис `user`
- `UserRegistrationCommand` (class, references) — сервис `user`

