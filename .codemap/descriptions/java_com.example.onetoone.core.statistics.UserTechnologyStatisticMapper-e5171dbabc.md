# UserTechnologyStatisticMapper

## Назначение
`interface` `com.example.onetoone.core.statistics.UserTechnologyStatisticMapper` в сервисе `statistics`.

## Методы
- `toResult(UserTechnologyStatistics)` → `UserTechnologyStatisticsResult`
- `toTechnologyStatisticsResult(UserTechnologyStatistics)` → `UserTechnologyStatisticsResult`
- `toFullUserStatisticsResult(UserTechnologyStatistics)` → `FullUserStatisticsResult`

## Зависимости
- `FullUserStatisticsResult` (class, imports) — сервис `statistics`
- `UserTechnologyStatisticsResult` (class, references) — сервис `statistics`
- `UserMapper` (interface, imports) — сервис `user`
- `FullUserStatisticsResult` (class, references) — сервис `statistics`
- `UserTechnologyStatistics` (class, references) — сервис `statistics`
- `UserMapper` (interface, references) — сервис `user`
- `UserTechnologyStatisticsResult` (class, imports) — сервис `statistics`
- `UserTechnologyStatistics` (class, imports) — сервис `statistics`

