# getFullUserStatistics

## Назначение
Метод `getFullUserStatistics(Long)` класса `StatisticController`.

## Возвращает
`ListView<FullUserStatisticsView>`

## Поведение
- вызывает `CommandBus.execute`

## Зависимости
- `execute` (method, calls) — сервис `shared`
