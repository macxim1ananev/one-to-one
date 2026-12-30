# GetOneToOne

## Назначение
Сценарий использования в сервисе `one_to_one`.

## Входы
- `id`: `Long`

## Выходы
- `id`: `long`
- `initiatorId`: `long`
- `opponentId`: `Long`
- `technology`: `TechnologyResult`
- `level`: `String`
- `dateTime`: `LocalDateTime`
- `status`: `String`
- `initiatorFeedback`: `String`
- `opponentFeedback`: `String`
- `comment`: `String`

## Поведение
- вызывает `OneToOnes.get`
- вызывает `OneToOneMapper.toResult`

## Зависимости
- `GetOneToOneCommand` (class, references) — сервис `one_to_one`
- `OneToOneMapper` (interface, references) — сервис `one_to_one`
- `OneToOneResult` (class, references) — сервис `one_to_one`
- `Interactor` (interface, implements) — сервис `shared`
- `GetOneToOneCommand` (class, imports) — сервис `one_to_one`
- `OneToOnes` (interface, references) — сервис `shared`
- `OneToOneMapper` (interface, imports) — сервис `one_to_one`
- `Interactor` (interface, imports) — сервис `shared`
- `ServiceException` (class, imports) — сервис `shared`
- `OneToOnes` (interface, imports) — сервис `shared`
- `Interactor` (interface, references) — сервис `shared`
- `ServiceException` (class, references) — сервис `shared`
- `OneToOneResult` (class, imports) — сервис `one_to_one`
