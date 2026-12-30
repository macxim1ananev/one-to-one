# execute

## Назначение
Метод `execute(GetUserTechnologyStatisticsCommand)` класса `GetUserTechnologyStatistics`.

## Возвращает
`ResultModelList<UserTechnologyStatisticsResult>`

## Поведение
- вызывает `UsersStatistics.get`
- вызывает `UsersTechnologyStatistics.getById`

## Зависимости
- `getById` (method, calls) — сервис `shared`
- `get` (method, calls) — сервис `shared`
