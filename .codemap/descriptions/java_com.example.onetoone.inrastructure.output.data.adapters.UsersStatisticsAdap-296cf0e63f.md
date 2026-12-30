# save

## Назначение
Метод `save(UserStatistics)` класса `UsersStatisticsAdapter`.

## Возвращает
`UserStatistics`

## Поведение
- вызывает `UsersStatisticsMapper.toModel`
- вызывает `UsersStatisticsMapper.toEntity`

## Зависимости
- `toEntity` (method, calls) — сервис `statistics`
- `toModel` (method, calls) — сервис `statistics`
