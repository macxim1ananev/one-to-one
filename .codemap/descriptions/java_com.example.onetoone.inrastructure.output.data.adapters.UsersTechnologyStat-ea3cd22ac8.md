# save

## Назначение
Метод `save(UserTechnologyStatistics)` класса `UsersTechnologyStatisticsAdapter`.

## Возвращает
`UserTechnologyStatistics`

## Поведение
- вызывает `UsersTechnologyStatisticsModelMapper.toModel`
- вызывает `UsersTechnologyStatisticsModelMapper.toEntity`

## Зависимости
- `toModel` (method, calls) — сервис `inrastructure`
- `toEntity` (method, calls) — сервис `inrastructure`
