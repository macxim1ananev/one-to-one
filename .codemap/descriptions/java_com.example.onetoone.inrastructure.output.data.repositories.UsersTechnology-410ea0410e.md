# UsersTechnologyStatisticsRepository

## Назначение
`interface` `com.example.onetoone.inrastructure.output.data.repositories.UsersTechnologyStatisticsRepository` в сервисе `inrastructure`.

## Методы
- `findAllByUserStatisticsId(Long)` → `List<UserTechnologyStatisticsModel>`
- `findAll(Specification<UserTechnologyStatisticsModel>,Pageable)` → `Page<UserTechnologyStatisticsModel>`

## Зависимости
- `UsersStatisticsModel` (class, imports) — сервис `inrastructure`
- `UserTechnologyStatisticsModel` (class, references) — сервис `inrastructure`
- `UserTechnologyStatisticsModel` (class, imports) — сервис `inrastructure`

