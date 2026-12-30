# create

## Назначение
Метод `create(CreateUserRequest)` класса `UserController`.

## Возвращает
`UserView`

## Поведение
- вызывает `CommandBus.execute`
- вызывает `UserViewMapper.toView`

## Зависимости
- `toView` (method, calls) — сервис `presentation`
- `execute` (method, calls) — сервис `shared`
