# execute

## Назначение
Метод `execute(GetFullUserStatisticsCommand)` класса `GetFullUsersStatisticsInteractor`.

## Возвращает
`ResultModelList<FullUserStatisticsResult>`

## Поведение
- вызывает `UsersStatistics.get`
- вызывает `UsersTechnologyStatistics.getById`

## Зависимости
- `get` (method, calls) — сервис `shared`
- `getById` (method, calls) — сервис `shared`
