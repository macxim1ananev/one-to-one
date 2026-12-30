# preRegistration

## Назначение
Метод `preRegistration(PreRegistrationUserRequest)` класса `UserController`.

## Возвращает
`UserView`

## Поведение
- вызывает `UserViewMapper.toViewFromPreRegistrar`
- вызывает `CommandBus.execute`

## Зависимости
- `toViewFromPreRegistrar` (method, calls) — сервис `presentation`
- `execute` (method, calls) — сервис `shared`
