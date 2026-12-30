# GetFilteredAndSortedUserTechnologyStatistics

## Назначение
Сценарий использования в сервисе `statistics`.

## Входы
- —

## Выходы
- `totalItems`: `long`
- `items`: `List<T>`

## Поведение
- вызывает `UsersTechnologyStatistics.getAll`

## Зависимости
- `Interactor` (interface, imports) — сервис `shared`
- `UserTechnologyStatisticsResult` (class, imports) — сервис `statistics`
- `GetFilteredAndSortedUserTechnologyStatisticsListCommand` (class, references) — сервис `statistics`
- `UserTechnologyStatisticMapper` (interface, imports) — сервис `statistics`
- `UserTechnologyStatisticMapper` (interface, references) — сервис `statistics`
- `GetListInteractor` (class, references) — сервис `shared`
- `GetListInteractor` (class, imports) — сервис `shared`
- `Interactor` (interface, implements) — сервис `shared`
- `GetListInteractor` (class, inherits) — сервис `shared`
- `Interactor` (interface, references) — сервис `shared`
- `UsersTechnologyStatistics` (interface, imports) — сервис `shared`
- `UsersStatistics` (interface, imports) — сервис `shared`
- `UsersTechnologyStatistics` (interface, references) — сервис `shared`
- `UserTechnologyStatisticsResult` (class, references) — сервис `statistics`
- `ResultModelList` (class, references) — сервис `shared`
- `ResultModelList` (class, imports) — сервис `shared`
- `GetFilteredAndSortedUserTechnologyStatisticsListCommand` (class, imports) — сервис `statistics`
- `UsersStatistics` (interface, references) — сервис `shared`
