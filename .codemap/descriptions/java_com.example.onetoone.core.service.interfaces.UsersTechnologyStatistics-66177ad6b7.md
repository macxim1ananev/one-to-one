# UsersTechnologyStatistics

## Назначение
`interface` `com.example.onetoone.core.service.interfaces.UsersTechnologyStatistics` в сервисе `shared`.

## Методы
- `save(UserTechnologyStatistics)` → `UserTechnologyStatistics`
- `getById(Long)` → `List<UserTechnologyStatistics>`
- `getAll(ListFilter)` → `EntityList<UserTechnologyStatistics>`

## Зависимости
- `UserTechnologyStatistics` (class, imports) — сервис `statistics`
- `EntityList` (class, references) — сервис `shared`
- `ListFilter` (class, imports) — сервис `shared`
- `UserTechnologyStatistics` (class, references) — сервис `statistics`
- `ListFilter` (class, references) — сервис `shared`
- `EntityList` (class, imports) — сервис `shared`

