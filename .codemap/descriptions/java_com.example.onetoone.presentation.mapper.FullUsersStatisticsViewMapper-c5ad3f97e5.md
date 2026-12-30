# FullUsersStatisticsViewMapper

## Назначение
`interface` `com.example.onetoone.presentation.mapper.FullUsersStatisticsViewMapper` в сервисе `presentation`.

## Методы
- `toView(FullUserStatisticsResult)` → `FullUserStatisticsView`
- `toTechnologyStatisticsView(UserTechnologyStatisticsResult)` → `UserTechnologyStatisticsView`

## Зависимости
- `FullUserStatisticsResult` (class, imports) — сервис `statistics`
- `UserTechnologyStatisticsResult` (class, references) — сервис `statistics`
- `UserTechnologyStatisticsResult` (class, imports) — сервис `statistics`
- `FullUserStatisticsResult` (class, references) — сервис `statistics`
- `UserTechnologyStatisticsView` (class, references) — сервис `presentation`
- `FullUserStatisticsView` (class, references) — сервис `presentation`
- `FullUserStatisticsView` (class, imports) — сервис `presentation`
- `UserTechnologyStatisticsView` (class, imports) — сервис `presentation`

