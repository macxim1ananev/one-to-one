# getAll

## Назначение
Метод `getAll(ListFilter)` класса `OneToOneAdapter`.

## Возвращает
`EntityList<OneToOne>`

## Поведение
- вызывает `OneToOneRepository.findAll`

## Зависимости
- `findAll` (method, calls) — сервис `inrastructure`
