# UserStatistics

## Назначение
`class` `com.example.onetoone.core.statistics.entity.UserStatistics` в сервисе `statistics`.

## Поля
- `id`: `Long`
- `user`: `User`
- `totalOneToOneCount`: `int`
- `totalQuestionCount`: `int`
- `totalPoint`: `int`

## Методы
- `plusTotalPoint(Integer)` → `void`
- `incrementOneToOneCount()` → `void`
- `incrementTotalQuestionCount(Integer)` → `void`

## Зависимости
- `User` (entity, imports) — сервис `user`
- `User` (entity, references) — сервис `user`

