# put

## Назначение
Метод `put(OneToOne)` класса `OneToOneAdapter`.

## Возвращает
`OneToOne`

## Поведение
- вызывает `OneToOneModelMapper.toModel`
- вызывает `OneToOneModelMapper.toEntity`

## Зависимости
- `toEntity` (method, calls) — сервис `inrastructure`
- `toModel` (method, calls) — сервис `inrastructure`
