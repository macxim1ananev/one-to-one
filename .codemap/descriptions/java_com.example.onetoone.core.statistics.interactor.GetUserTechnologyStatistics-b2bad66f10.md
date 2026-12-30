# GetUserTechnologyStatistics

## Назначение
Сценарий использования в сервисе `statistics`.

## Входы
- `id`: `Long`

## Выходы
- `totalItems`: `long`
- `items`: `List<T>`

## Поведение
- вызывает `UsersStatistics.get`
- вызывает `UsersTechnologyStatistics.getById`

## Зависимости
- `UsersTechnologyStatistics` (interface, imports) — сервис `shared`
- `UserTechnologyStatisticsResult` (class, references) — сервис `statistics`
- `ResultModelList` (class, imports) — сервис `shared`
- `UserTechnologyStatisticsResult` (class, imports) — сервис `statistics`
- `UserTechnologyStatisticMapper` (interface, imports) — сервис `statistics`
- `ResultModelList` (class, references) — сервис `shared`
- `EntityList` (class, imports) — сервис `shared`
- `Interactor` (interface, implements) — сервис `shared`
- `EntityList` (class, references) — сервис `shared`
- `UsersStatistics` (interface, imports) — сервис `shared`
- `Interactor` (interface, references) — сервис `shared`
- `ServiceException` (class, references) — сервис `shared`
- `UserTechnologyStatisticMapper` (interface, references) — сервис `statistics`
- `Interactor` (interface, imports) — сервис `shared`
- `UsersTechnologyStatistics` (interface, references) — сервис `shared`
- `GetUserTechnologyStatisticsCommand` (class, references) — сервис `statistics`
- `ServiceException` (class, imports) — сервис `shared`
- `GetUserTechnologyStatisticsCommand` (class, imports) — сервис `statistics`
- `UsersStatistics` (interface, references) — сервис `shared`
