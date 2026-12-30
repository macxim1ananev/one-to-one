# getUserTechnologyStatistics

## Назначение
Метод `getUserTechnologyStatistics(Long)` класса `StatisticController`.

## Возвращает
`ListView<UserTechnologyStatisticsView>`

## Поведение
- вызывает `CommandBus.execute`

## Зависимости
- `execute` (method, calls) — сервис `shared`
