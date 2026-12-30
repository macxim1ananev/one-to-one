# GetUsersStatisticsInterator

## Назначение
Сценарий использования в сервисе `statistics`.

## Входы
- `id`: `Long`

## Выходы
- `id`: `Long`
- `user`: `UserResult`
- `totalOneToOneCount`: `int`
- `totalQuestionCount`: `int`
- `totalPoint`: `int`

## Поведение
- вызывает `UsersStatistics.get`
- вызывает `UsersStatisticsMapper.toResult`

## Зависимости
- `UserStatisticsResult` (class, imports) — сервис `statistics`
- `ServiceException` (class, imports) — сервис `shared`
- `Interactor` (interface, references) — сервис `shared`
- `UsersStatistics` (interface, references) — сервис `shared`
- `UsersStatistics` (interface, imports) — сервис `shared`
- `UsersStatisticsMapper` (interface, references) — сервис `statistics`
- `UsersStatisticsMapper` (interface, imports) — сервис `statistics`
- `Interactor` (interface, imports) — сервис `shared`
- `UserStatisticsResult` (class, references) — сервис `statistics`
- `GetUserStatisticsCommand` (class, imports) — сервис `statistics`
- `ServiceException` (class, references) — сервис `shared`
- `Interactor` (interface, implements) — сервис `shared`
- `GetUserStatisticsCommand` (class, references) — сервис `statistics`
