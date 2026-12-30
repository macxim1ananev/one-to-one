# UpdateOneToOne

## Назначение
Сценарий использования в сервисе `one_to_one`.

## Входы
- `id`: `Long`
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
- вызывает `OneToOnes.get`
- вызывает `Technologies.get`
- вызывает `OneToOneMapper.updateEntity`
- вызывает `OneToOneMapper.toResult`
- вызывает `OneToOnes.put`

## Зависимости
- `OneToOnes` (interface, imports) — сервис `shared`
- `Technologies` (interface, imports) — сервис `shared`
- `UpdateOneToOneCommand` (class, references) — сервис `one_to_one`
- `Interactor` (interface, imports) — сервис `shared`
- `ServiceException` (class, references) — сервис `shared`
- `Interactor` (interface, implements) — сервис `shared`
- `OneToOneResult` (class, imports) — сервис `one_to_one`
- `OneToOnes` (interface, references) — сервис `shared`
- `OneToOneMapper` (interface, references) — сервис `one_to_one`
- `OneToOneStatus` (enum, imports) — сервис `one_to_one`
- `ServiceException` (class, imports) — сервис `shared`
- `OneToOneResult` (class, references) — сервис `one_to_one`
- `OneToOneMapper` (interface, imports) — сервис `one_to_one`
- `Interactor` (interface, references) — сервис `shared`
- `UpdateOneToOneCommand` (class, imports) — сервис `one_to_one`
- `Technologies` (interface, references) — сервис `shared`
