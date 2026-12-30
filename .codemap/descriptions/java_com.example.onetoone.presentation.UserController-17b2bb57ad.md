# UserController

## Назначение
`class` `com.example.onetoone.presentation.UserController` в сервисе `presentation`.

## Поля
- `commandBus`: `CommandBus`
- `mapper`: `UserViewMapper`
- `verificationService`: `VerificationService`

## Методы
- `create(CreateUserRequest)` → `UserView`
- `confirmUserRegistration(String)` → `String`
- `preRegistration(PreRegistrationUserRequest)` → `UserView`
- `get(Long)` → `UserView`

## Зависимости
- `UserView` (class, references) — сервис `presentation`
- `UserViewMapper` (interface, imports) — сервис `presentation`
- `Permissions` (enum, imports) — сервис `user`
- `PreRegistrationUserRequest` (class, imports) — сервис `presentation`
- `PreRegistrationUserRequest` (class, references) — сервис `presentation`
- `CreateUserRequest` (class, references) — сервис `presentation`
- `CreateUserCommand` (class, imports) — сервис `user`
- `GetUserCommand` (class, imports) — сервис `user`
- `CommandBus` (interface, references) — сервис `shared`
- `PreRegistrationUserCommand` (class, imports) — сервис `user`
- `VerificationService` (interface, references) — сервис `inrastructure`
- `UserViewMapper` (interface, references) — сервис `presentation`
- `CreateUserRequest` (class, imports) — сервис `presentation`
- `UserView` (class, imports) — сервис `presentation`
- `VerificationService` (interface, imports) — сервис `inrastructure`
- `CommandBus` (interface, imports) — сервис `shared`
- `UserResult` (class, references) — сервис `user`
- `UserResult` (class, imports) — сервис `user`

