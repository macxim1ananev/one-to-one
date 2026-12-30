# execute

## Назначение
Метод `execute(AddTechnologyCommand)` класса `AddTechnology`.

## Возвращает
`TechnologyResult`

## Поведение
- вызывает `TechnologyMapper.toEntity`
- вызывает `TechnologyMapper.toResult`
- вызывает `Technologies.put`

## Зависимости
- `put` (method, calls) — сервис `shared`
- `toEntity` (method, calls) — сервис `technology`
- `toResult` (method, calls) — сервис `technology`
