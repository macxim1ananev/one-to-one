# UsersStatisticsRepository

## Назначение
`interface` `com.example.onetoone.inrastructure.output.data.repositories.UsersStatisticsRepository` в сервисе `inrastructure`.

## Методы
- `findByUserId(Long)` → `Optional<UsersStatisticsModel>`
- `findAll(Specification<UsersStatisticsModel>,Pageable)` → `Page<UsersStatisticsModel>`

## Зависимости
- `UsersStatisticsModel` (class, imports) — сервис `inrastructure`
- `UsersStatisticsModel` (class, references) — сервис `inrastructure`

