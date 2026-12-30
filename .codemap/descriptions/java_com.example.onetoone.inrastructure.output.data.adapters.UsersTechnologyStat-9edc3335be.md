# getAll

## Назначение
Метод `getAll(ListFilter)` класса `UsersTechnologyStatisticsAdapter`.

## Возвращает
`EntityList<UserTechnologyStatistics>`

## Поведение
- вызывает `UsersTechnologyStatisticsRepository.findAll`

## Зависимости
- `findAll` (method, calls) — сервис `inrastructure`
