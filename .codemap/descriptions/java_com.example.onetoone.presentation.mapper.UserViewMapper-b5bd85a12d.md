# UserViewMapper

## Назначение
`interface` `com.example.onetoone.presentation.mapper.UserViewMapper` в сервисе `presentation`.

## Методы
- `toView(UserResult)` → `UserView`
- `toViewFromPreRegistrar(PreRegistrationUserResult)` → `UserView`

## Зависимости
- `UserView` (class, imports) — сервис `presentation`
- `PreRegistrationUserResult` (class, imports) — сервис `user`
- `UserView` (class, references) — сервис `presentation`
- `UserResult` (class, imports) — сервис `user`
- `UserResult` (class, references) — сервис `user`
- `PreRegistrationUserResult` (class, references) — сервис `user`

