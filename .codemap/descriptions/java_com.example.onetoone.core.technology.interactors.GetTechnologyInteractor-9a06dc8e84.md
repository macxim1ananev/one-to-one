# GetTechnology

## Назначение
Сценарий использования в сервисе `technology`.

## Входы
- `id`: `Long`

## Выходы
- `id`: `Long`
- `name`: `String`

## Поведение
- вызывает `Technologies.get`
- вызывает `TechnologyMapper.toResult`

## Зависимости
- `GetTechnologyCommand` (class, references) — сервис `technology`
- `ServiceException` (class, references) — сервис `shared`
- `ServiceException` (class, imports) — сервис `shared`
- `Interactor` (interface, references) — сервис `shared`
- `Technologies` (interface, references) — сервис `shared`
- `TechnologyMapper` (interface, references) — сервис `technology`
- `Technologies` (interface, imports) — сервис `shared`
- `TechnologyResult` (class, imports) — сервис `technology`
- `GetTechnologyCommand` (class, imports) — сервис `technology`
- `Interactor` (interface, implements) — сервис `shared`
- `TechnologyResult` (class, references) — сервис `technology`
- `TechnologyMapper` (interface, imports) — сервис `technology`
- `Interactor` (interface, imports) — сервис `shared`
