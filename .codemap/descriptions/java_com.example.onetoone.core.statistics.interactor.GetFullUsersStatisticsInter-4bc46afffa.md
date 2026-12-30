# GetFullUsersStatisticsInteractor

## Назначение
`class` `com.example.onetoone.core.statistics.interactor.GetFullUsersStatisticsInteractor` в сервисе `statistics`.

## Поля
- `usersTechnologyStatistics`: `UsersTechnologyStatistics`
- `usersStatistics`: `UsersStatistics`
- `mapper`: `UserTechnologyStatisticMapper`

## Методы
- `execute(GetFullUserStatisticsCommand)` → `ResultModelList<FullUserStatisticsResult>`

## Зависимости
- `ResultModelList` (class, references) — сервис `shared`
- `GetFullUserStatisticsCommand` (class, imports) — сервис `statistics`
- `FullUserStatisticsResult` (class, imports) — сервис `statistics`
- `EntityList` (class, imports) — сервис `shared`
- `ServiceException` (class, imports) — сервис `shared`
- `UserTechnologyStatisticMapper` (interface, references) — сервис `statistics`
- `UsersStatistics` (interface, imports) — сервис `shared`
- `UsersTechnologyStatistics` (interface, references) — сервис `shared`
- `FullUserStatisticsResult` (class, references) — сервис `statistics`
- `ResultModelList` (class, imports) — сервис `shared`
- `UsersStatistics` (interface, references) — сервис `shared`
- `ServiceException` (class, references) — сервис `shared`
- `Interactor` (interface, imports) — сервис `shared`
- `Interactor` (interface, references) — сервис `shared`
- `UsersTechnologyStatistics` (interface, imports) — сервис `shared`
- `GetFullUserStatisticsCommand` (class, references) — сервис `statistics`
- `UserTechnologyStatisticMapper` (interface, imports) — сервис `statistics`
- `EntityList` (class, references) — сервис `shared`

