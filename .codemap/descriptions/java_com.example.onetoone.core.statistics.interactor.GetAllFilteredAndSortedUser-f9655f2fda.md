# execute

## Назначение
Метод `execute(GetFilteredAndSortedUserStatisticsListCommand)` класса `GetAllFilteredAndSortedUserStatistics`.

## Возвращает
`ResultModelList<UserStatisticsResult>`

## Поведение
- вызывает `UsersStatistics.getAll`

## Зависимости
- `getAll` (method, calls) — сервис `shared`
