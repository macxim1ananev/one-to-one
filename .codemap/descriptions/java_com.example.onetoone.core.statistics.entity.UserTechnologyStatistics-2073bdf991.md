# UserTechnologyStatistics

## Назначение
`class` `com.example.onetoone.core.statistics.entity.UserTechnologyStatistics` в сервисе `statistics`.

## Поля
- `id`: `Long`
- `userStatistics`: `UserStatistics`
- `technology`: `Technology`
- `questionCount`: `int`
- `totalPoint`: `int`

## Методы
- `incrementQuestionCount()` → `void`
- `plusTotalPoint(Integer)` → `void`

## Зависимости
- `Technology` (entity, imports) — сервис `technology`
- `Technology` (entity, references) — сервис `technology`
- `UserStatistics` (class, references) — сервис `statistics`

