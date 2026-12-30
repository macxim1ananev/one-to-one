# UsersStatisticsAdapter

## Назначение
`class` `com.example.onetoone.inrastructure.output.data.adapters.UsersStatisticsAdapter` в сервисе `inrastructure`.

## Поля
- `repository`: `UsersStatisticsRepository`
- `mapper`: `UsersStatisticsMapper`

## Методы
- `get(Long)` → `Optional<UserStatistics>`
- `save(UserStatistics)` → `UserStatistics`
- `getAll(ListFilter)` → `EntityList<UserStatistics>`

## Зависимости
- `UsersStatisticsRepository` (interface, imports) — сервис `inrastructure`
- `UsersStatistics` (interface, references) — сервис `shared`
- `ListFilter` (class, references) — сервис `shared`
- `FilteringAndSortingAdapter` (class, imports) — сервис `inrastructure`
- `UsersStatisticsMapper` (interface, imports) — сервис `statistics`
- `UserStatistics` (class, imports) — сервис `statistics`
- `FilteringAndSortingAdapter` (class, inherits) — сервис `inrastructure`
- `ListFilter` (class, imports) — сервис `shared`
- `UsersStatistics` (interface, implements) — сервис `shared`
- `FilteringAndSortingAdapter` (class, references) — сервис `inrastructure`
- `UserStatistics` (class, references) — сервис `statistics`
- `UsersStatisticsModel` (class, imports) — сервис `inrastructure`
- `UsersStatisticsRepository` (interface, references) — сервис `inrastructure`
- `UsersStatisticsMapper` (interface, references) — сервис `statistics`
- `UsersStatisticsModel` (class, references) — сервис `inrastructure`
- `UsersStatistics` (interface, imports) — сервис `shared`
- `EntityList` (class, references) — сервис `shared`
- `EntityList` (class, imports) — сервис `shared`

