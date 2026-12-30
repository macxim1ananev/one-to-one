# FullUserStatisticsResult

## Назначение
`class` `com.example.onetoone.core.statistics.result.FullUserStatisticsResult` в сервисе `statistics`.

## Поля
- `id`: `Long`
- `userStatistics`: `UserStatisticsResult`
- `technology`: `TechnologyResult`
- `questionCount`: `int`
- `totalPoint`: `int`

## Зависимости
- `TechnologyResult` (class, references) — сервис `technology`
- `TechnologyResult` (class, imports) — сервис `technology`
- `UserStatisticsResult` (class, references) — сервис `statistics`

