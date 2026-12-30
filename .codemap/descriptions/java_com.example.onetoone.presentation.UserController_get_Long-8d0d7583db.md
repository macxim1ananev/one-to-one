# get

## Назначение
Метод `get(Long)` класса `UserController`.

## Возвращает
`UserView`

## Поведение
- вызывает `UserViewMapper.toView`
- вызывает `CommandBus.execute`

## Зависимости
- `toView` (method, calls) — сервис `presentation`
- `execute` (method, calls) — сервис `shared`
