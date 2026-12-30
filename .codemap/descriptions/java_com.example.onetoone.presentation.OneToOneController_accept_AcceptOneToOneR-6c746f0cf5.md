# accept

## Назначение
Метод `accept(AcceptOneToOneRequest)` класса `OneToOneController`.

## Возвращает
`OneToOneView`

## Поведение
- вызывает `OneToOneViewMapper.toView`
- вызывает `CommandBus.execute`

## Зависимости
- `toView` (method, calls) — сервис `presentation`
- `execute` (method, calls) — сервис `shared`
