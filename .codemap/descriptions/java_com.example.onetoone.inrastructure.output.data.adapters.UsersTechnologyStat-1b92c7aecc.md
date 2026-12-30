# UsersTechnologyStatisticsAdapter

## Назначение
`class` `com.example.onetoone.inrastructure.output.data.adapters.UsersTechnologyStatisticsAdapter` в сервисе `inrastructure`.

## Поля
- `repository`: `UsersTechnologyStatisticsRepository`
- `mapper`: `UsersTechnologyStatisticsModelMapper`

## Методы
- `save(UserTechnologyStatistics)` → `UserTechnologyStatistics`
- `getById(Long)` → `List<UserTechnologyStatistics>`
- `getAll(ListFilter)` → `EntityList<UserTechnologyStatistics>`

## Зависимости
- `EntityList` (class, references) — сервис `shared`
- `UserTechnologyStatistics` (class, references) — сервис `statistics`
- `FilteringAndSortingAdapter` (class, imports) — сервис `inrastructure`
- `UserTechnologyStatisticsModel` (class, imports) — сервис `inrastructure`
- `UsersTechnologyStatisticsModelMapper` (interface, imports) — сервис `inrastructure`
- `UsersTechnologyStatistics` (interface, references) — сервис `shared`
- `UsersTechnologyStatisticsModelMapper` (interface, references) — сервис `inrastructure`
- `UsersTechnologyStatisticsRepository` (interface, imports) — сервис `inrastructure`
- `UserTechnologyStatistics` (class, imports) — сервис `statistics`
- `UsersTechnologyStatisticsRepository` (interface, references) — сервис `inrastructure`
- `FilteringAndSortingAdapter` (class, references) — сервис `inrastructure`
- `FilteringAndSortingAdapter` (class, inherits) — сервис `inrastructure`
- `EntityList` (class, imports) — сервис `shared`
- `UsersTechnologyStatistics` (interface, imports) — сервис `shared`
- `ListFilter` (class, imports) — сервис `shared`
- `UsersTechnologyStatistics` (interface, implements) — сервис `shared`
- `ListFilter` (class, references) — сервис `shared`
- `UserTechnologyStatisticsModel` (class, references) — сервис `inrastructure`

