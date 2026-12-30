# UsersStatistics

## Назначение
`interface` `com.example.onetoone.core.service.interfaces.UsersStatistics` в сервисе `shared`.

## Методы
- `get(Long)` → `Optional<UserStatistics>`
- `save(UserStatistics)` → `UserStatistics`
- `getAll(ListFilter)` → `EntityList<UserStatistics>`

## Зависимости
- `UserStatistics` (class, imports) — сервис `statistics`
- `EntityList` (class, imports) — сервис `shared`
- `UserStatistics` (class, references) — сервис `statistics`
- `ListFilter` (class, imports) — сервис `shared`
- `ListFilter` (class, references) — сервис `shared`
- `EntityList` (class, references) — сервис `shared`

