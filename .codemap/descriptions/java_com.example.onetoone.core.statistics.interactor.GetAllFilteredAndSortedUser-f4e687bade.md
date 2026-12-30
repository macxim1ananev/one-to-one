# GetAllFilteredAndSortedUserStatistics

## Назначение
Сценарий использования в сервисе `statistics`.

## Входы
- —

## Выходы
- `totalItems`: `long`
- `items`: `List<T>`

## Поведение
- вызывает `UsersStatistics.getAll`

## Зависимости
- `Interactor` (interface, imports) — сервис `shared`
- `GetListInteractor` (class, inherits) — сервис `shared`
- `GetFilteredAndSortedUserStatisticsListCommand` (class, imports) — сервис `statistics`
- `UsersStatisticsMapper` (interface, references) — сервис `statistics`
- `Interactor` (interface, references) — сервис `shared`
- `UsersStatistics` (interface, imports) — сервис `shared`
- `GetListInteractor` (class, imports) — сервис `shared`
- `ResultModelList` (class, references) — сервис `shared`
- `UserStatisticsResult` (class, imports) — сервис `statistics`
- `ResultModelList` (class, imports) — сервис `shared`
- `UsersStatistics` (interface, references) — сервис `shared`
- `UserStatisticsResult` (class, references) — сервис `statistics`
- `UsersStatisticsMapper` (interface, imports) — сервис `statistics`
- `GetListInteractor` (class, references) — сервис `shared`
- `GetFilteredAndSortedUserStatisticsListCommand` (class, references) — сервис `statistics`
- `Interactor` (interface, implements) — сервис `shared`
