# UsersTechnologyStatisticsModelMapper

## Назначение
`interface` `com.example.onetoone.inrastructure.output.data.mappers.UsersTechnologyStatisticsModelMapper` в сервисе `inrastructure`.

## Методы
- `toModel(UserTechnologyStatistics)` → `UserTechnologyStatisticsModel`
- `toEntity(UserTechnologyStatisticsModel)` → `UserTechnologyStatistics`

## Зависимости
- `UserTechnologyStatistics` (class, references) — сервис `statistics`
- `UserTechnologyStatisticsModel` (class, references) — сервис `inrastructure`
- `UsersStatisticsMapper` (interface, references) — сервис `statistics`
- `UserTechnologyStatistics` (class, imports) — сервис `statistics`
- `UserTechnologyStatisticsModel` (class, imports) — сервис `inrastructure`
- `UsersStatisticsMapper` (interface, imports) — сервис `statistics`

