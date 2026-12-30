# StatisticController

## Назначение
`class` `com.example.onetoone.presentation.StatisticController` в сервисе `presentation`.

## Поля
- `commandBus`: `CommandBus`
- `statisticsViewMapper`: `UsersStatisticsViewMapper`
- `fullStatisticsViewMapper`: `FullUsersStatisticsViewMapper`

## Методы
- `getAllUserStatistics(int,int,String,String)` → `ListView<UserStatisticsView>`
- `getUserStatistics(Long)` → `UserStatisticsView`
- `getFullUserStatistics(Long)` → `ListView<FullUserStatisticsView>`
- `getUserTechnologyStatistics(Long)` → `ListView<UserTechnologyStatisticsView>`
- `getAllUserTechnologyStatistics(int,int,String,String)` → `ListView<UserTechnologyStatisticsView>`

## Зависимости
- `CommandBus` (interface, imports) — сервис `shared`
- `UserTechnologyStatisticsResult` (class, imports) — сервис `statistics`
- `UserStatisticsResult` (class, references) — сервис `statistics`
- `UserTechnologyStatisticsResult` (class, references) — сервис `statistics`
- `UserStatisticsResult` (class, imports) — сервис `statistics`
- `Permissions` (enum, imports) — сервис `user`
- `GetFilteredAndSortedUserStatisticsListCommand` (class, imports) — сервис `statistics`
- `GetUserStatisticsCommand` (class, imports) — сервис `statistics`
- `UsersStatisticsViewMapper` (interface, references) — сервис `presentation`
- `ResultModelList` (class, imports) — сервис `shared`
- `FullUserStatisticsResult` (class, references) — сервис `statistics`
- `FullUsersStatisticsViewMapper` (interface, imports) — сервис `presentation`
- `FullUserStatisticsResult` (class, imports) — сервис `statistics`
- `FullUsersStatisticsViewMapper` (interface, references) — сервис `presentation`
- `UserTechnologyStatisticsView` (class, references) — сервис `presentation`
- `UserStatisticsView` (class, imports) — сервис `presentation`
- `GetFilteredAndSortedUserTechnologyStatisticsListCommand` (class, imports) — сервис `statistics`
- `FullUserStatisticsView` (class, imports) — сервис `presentation`
- `ListView` (class, imports) — сервис `presentation`
- `ListView` (class, references) — сервис `presentation`
- `GetFullUserStatisticsCommand` (class, imports) — сервис `statistics`
- `UserTechnologyStatisticsView` (class, imports) — сервис `presentation`
- `ResultModelList` (class, references) — сервис `shared`
- `GetUserTechnologyStatisticsCommand` (class, imports) — сервис `statistics`
- `CommandBus` (interface, references) — сервис `shared`
- `UserStatisticsView` (class, references) — сервис `presentation`
- `UsersStatisticsViewMapper` (interface, imports) — сервис `presentation`
- `FullUserStatisticsView` (class, references) — сервис `presentation`

