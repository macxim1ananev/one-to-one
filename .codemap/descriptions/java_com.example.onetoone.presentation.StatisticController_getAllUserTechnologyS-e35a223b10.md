# getAllUserTechnologyStatistics

## Назначение
Метод `getAllUserTechnologyStatistics(int,int,String,String)` класса `StatisticController`.

## Возвращает
`ListView<UserTechnologyStatisticsView>`

## Поведение
- вызывает `CommandBus.execute`

## Зависимости
- `execute` (method, calls) — сервис `shared`
