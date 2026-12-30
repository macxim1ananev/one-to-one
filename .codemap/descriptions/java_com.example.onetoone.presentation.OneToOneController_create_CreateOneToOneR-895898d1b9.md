# create

## Назначение
Метод `create(CreateOneToOneRequest)` класса `OneToOneController`.

## Возвращает
`OneToOneView`

## Поведение
- вызывает `OneToOneViewMapper.toView`
- вызывает `CommandBus.execute`

## Зависимости
- `execute` (method, calls) — сервис `shared`
- `toView` (method, calls) — сервис `presentation`
