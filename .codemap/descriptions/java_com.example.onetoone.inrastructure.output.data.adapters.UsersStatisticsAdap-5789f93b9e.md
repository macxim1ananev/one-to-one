# getAll

## Назначение
Метод `getAll(ListFilter)` класса `UsersStatisticsAdapter`.

## Возвращает
`EntityList<UserStatistics>`

## Поведение
- вызывает `UsersStatisticsRepository.findAll`

## Зависимости
- `findAll` (method, calls) — сервис `inrastructure`
