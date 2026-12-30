# getAll

## Назначение
Метод `getAll(ListFilter)` класса `TechnologyAdapter`.

## Возвращает
`EntityList<Technology>`

## Поведение
- вызывает `TechnologyRepository.findAll`

## Зависимости
- `findAll` (method, calls) — сервис `inrastructure`
