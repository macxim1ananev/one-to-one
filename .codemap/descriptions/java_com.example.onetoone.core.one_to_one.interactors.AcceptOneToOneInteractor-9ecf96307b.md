# AcceptOneToOne

## Назначение
Сценарий использования в сервисе `one_to_one`.

## Входы
- `opponentId`: `long`
- `oneToOneId`: `long`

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
- вызывает `Users.get`
- вызывает `OneToOneMapper.toResult`
- вызывает `OneToOnes.put`

## Зависимости
- `Interactor` (interface, implements) — сервис `shared`
- `Interactor` (interface, imports) — сервис `shared`
- `OneToOneStatus` (enum, imports) — сервис `one_to_one`
- `OneToOnes` (interface, references) — сервис `shared`
- `ServiceException` (class, imports) — сервис `shared`
- `OneToOneMapper` (interface, references) — сервис `one_to_one`
- `AcceptOneToOneCommand` (class, imports) — сервис `one_to_one`
- `Users` (interface, imports) — сервис `shared`
- `OneToOneMapper` (interface, imports) — сервис `one_to_one`
- `Users` (interface, references) — сервис `shared`
- `AcceptOneToOneCommand` (class, references) — сервис `one_to_one`
- `ServiceException` (class, references) — сервис `shared`
- `Interactor` (interface, references) — сервис `shared`
- `OneToOneResult` (class, references) — сервис `one_to_one`
- `OneToOneResult` (class, imports) — сервис `one_to_one`
- `OneToOnes` (interface, imports) — сервис `shared`
