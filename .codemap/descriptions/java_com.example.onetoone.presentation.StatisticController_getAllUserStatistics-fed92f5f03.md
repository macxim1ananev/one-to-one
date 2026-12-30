# getAllUserStatistics

## Назначение
Метод `getAllUserStatistics(int,int,String,String)` класса `StatisticController`.

## Возвращает
`ListView<UserStatisticsView>`

## Поведение
- вызывает `CommandBus.execute`

## Зависимости
- `execute` (method, calls) — сервис `shared`
