# add

## Назначение
Метод `add(AddTechnologyRequest)` класса `TechnologyController`.

## Возвращает
`TechnologyView`

## Поведение
- вызывает `TechnologyViewMapper.toView`
- вызывает `CommandBus.execute`

## Зависимости
- `execute` (method, calls) — сервис `shared`
- `toView` (method, calls) — сервис `presentation`
