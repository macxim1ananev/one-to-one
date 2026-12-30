# GetTechnologyList

## Назначение
Сценарий использования в сервисе `technology`.

## Входы
- —

## Выходы
- `totalItems`: `long`
- `items`: `List<T>`

## Поведение
- вызывает `Technologies.getAll`

## Зависимости
- `GetFilteredAndSortedTechnologyListCommand` (class, references) — сервис `technology`
- `Interactor` (interface, imports) — сервис `shared`
- `ResultModelList` (class, references) — сервис `shared`
- `GetListInteractor` (class, references) — сервис `shared`
- `Technology` (entity, references) — сервис `technology`
- `TechnologyMapper` (interface, imports) — сервис `technology`
- `Interactor` (interface, references) — сервис `shared`
- `TechnologyResult` (class, references) — сервис `technology`
- `TechnologyResult` (class, imports) — сервис `technology`
- `Technologies` (interface, imports) — сервис `shared`
- `GetListInteractor` (class, imports) — сервис `shared`
- `Technology` (entity, imports) — сервис `technology`
- `GetListInteractor` (class, inherits) — сервис `shared`
- `ResultModelList` (class, imports) — сервис `shared`
- `Interactor` (interface, implements) — сервис `shared`
- `Technologies` (interface, references) — сервис `shared`
- `TechnologyMapper` (interface, references) — сервис `technology`
- `GetFilteredAndSortedTechnologyListCommand` (class, imports) — сервис `technology`
