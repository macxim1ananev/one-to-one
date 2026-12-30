# execute

## Назначение
Метод `execute(GetTechnologyCommand)` класса `GetTechnology`.

## Возвращает
`TechnologyResult`

## Поведение
- вызывает `Technologies.get`
- вызывает `TechnologyMapper.toResult`

## Зависимости
- `get` (method, calls) — сервис `shared`
- `toResult` (method, calls) — сервис `technology`
