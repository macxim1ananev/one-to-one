# getUserStatistics

## Назначение
Метод `getUserStatistics(Long)` класса `StatisticController`.

## Возвращает
`UserStatisticsView`

## Поведение
- вызывает `UsersStatisticsViewMapper.toView`
- вызывает `CommandBus.execute`

## Зависимости
- `toView` (method, calls) — сервис `presentation`
- `execute` (method, calls) — сервис `shared`
