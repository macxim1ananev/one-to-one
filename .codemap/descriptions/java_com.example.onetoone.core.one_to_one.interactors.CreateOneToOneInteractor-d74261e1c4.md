# CreateOneToOne

## Назначение
Сценарий использования в сервисе `one_to_one`.

## Входы
- `initiatorId`: `long`
- `technologyId`: `Long`
- `levelId`: `Integer`
- `dateTime`: `LocalDateTime`
- `comment`: `String`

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
- вызывает `Technologies.get`
- вызывает `Users.get`
- вызывает `OneToOneMapper.toEntity`
- вызывает `OneToOneMapper.toResult`
- вызывает `OneToOnes.put`

## Зависимости
- `Users` (interface, references) — сервис `shared`
- `Interactor` (interface, implements) — сервис `shared`
- `OneToOneMapper` (interface, imports) — сервис `one_to_one`
- `ServiceException` (class, references) — сервис `shared`
- `OneToOneResult` (class, references) — сервис `one_to_one`
- `CreateOneToOneCommand` (class, references) — сервис `one_to_one`
- `Users` (interface, imports) — сервис `shared`
- `OneToOneMapper` (interface, references) — сервис `one_to_one`
- `CreateOneToOneCommand` (class, imports) — сервис `one_to_one`
- `Technologies` (interface, references) — сервис `shared`
- `OneToOnes` (interface, imports) — сервис `shared`
- `Interactor` (interface, imports) — сервис `shared`
- `Technologies` (interface, imports) — сервис `shared`
- `OneToOneResult` (class, imports) — сервис `one_to_one`
- `OneToOnes` (interface, references) — сервис `shared`
- `ServiceException` (class, imports) — сервис `shared`
- `Interactor` (interface, references) — сервис `shared`
