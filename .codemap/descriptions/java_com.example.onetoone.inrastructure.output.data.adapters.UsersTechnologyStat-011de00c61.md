# getById

## Назначение
Метод `getById(Long)` класса `UsersTechnologyStatisticsAdapter`.

## Возвращает
`List<UserTechnologyStatistics>`

## Поведение
- вызывает `UsersTechnologyStatisticsRepository.findAllByUserStatisticsId`

## Зависимости
- `findAllByUserStatisticsId` (method, calls) — сервис `inrastructure`
