# AddTechnology

## Назначение
Сценарий использования в сервисе `technology`.

## Входы
- `name`: `String`

## Выходы
- `id`: `Long`
- `name`: `String`

## Поведение
- вызывает `TechnologyMapper.toEntity`
- вызывает `TechnologyMapper.toResult`
- вызывает `Technologies.put`

## Зависимости
- `TechnologyMapper` (interface, references) — сервис `technology`
- `Technologies` (interface, references) — сервис `shared`
- `Interactor` (interface, implements) — сервис `shared`
- `Interactor` (interface, references) — сервис `shared`
- `Technologies` (interface, imports) — сервис `shared`
- `AddTechnologyCommand` (class, imports) — сервис `technology`
- `TechnologyResult` (class, imports) — сервис `technology`
- `TechnologyMapper` (interface, imports) — сервис `technology`
- `Interactor` (interface, imports) — сервис `shared`
- `AddTechnologyCommand` (class, references) — сервис `technology`
- `TechnologyResult` (class, references) — сервис `technology`
