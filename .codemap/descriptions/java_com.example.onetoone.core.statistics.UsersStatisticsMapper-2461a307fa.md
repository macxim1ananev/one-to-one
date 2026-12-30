# UsersStatisticsMapper

## Назначение
`interface` `com.example.onetoone.core.statistics.UsersStatisticsMapper` в сервисе `statistics`.

## Методы
- `toEntity(UsersStatisticsModel)` → `UserStatistics`
- `toModel(UserStatistics)` → `UsersStatisticsModel`
- `toResult(UserStatistics)` → `UserStatisticsResult`

## Зависимости
- `UserStatistics` (class, references) — сервис `statistics`
- `UserMapper` (interface, imports) — сервис `user`
- `UserStatisticsResult` (class, imports) — сервис `statistics`
- `UsersStatisticsModel` (class, references) — сервис `inrastructure`
- `UserStatistics` (class, imports) — сервис `statistics`
- `UsersStatisticsModel` (class, imports) — сервис `inrastructure`
- `UserMapper` (interface, references) — сервис `user`
- `UserStatisticsResult` (class, references) — сервис `statistics`

