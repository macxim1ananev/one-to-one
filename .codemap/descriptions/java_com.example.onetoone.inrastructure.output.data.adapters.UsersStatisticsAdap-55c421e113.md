# get

## Назначение
Метод `get(Long)` класса `UsersStatisticsAdapter`.

## Возвращает
`Optional<UserStatistics>`

## Поведение
- вызывает `UsersStatisticsRepository.findByUserId`

## Зависимости
- `findByUserId` (method, calls) — сервис `inrastructure`
