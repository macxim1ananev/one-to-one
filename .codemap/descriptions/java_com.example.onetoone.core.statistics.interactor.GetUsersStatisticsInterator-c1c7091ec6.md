# execute

## Назначение
Метод `execute(GetUserStatisticsCommand)` класса `GetUsersStatisticsInterator`.

## Возвращает
`UserStatisticsResult`

## Поведение
- вызывает `UsersStatistics.get`
- вызывает `UsersStatisticsMapper.toResult`

## Зависимости
- `toResult` (method, calls) — сервис `statistics`
- `get` (method, calls) — сервис `shared`
