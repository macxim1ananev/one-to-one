# CloseOneToOne

## Назначение
Сценарий использования в сервисе `one_to_one`.

## Входы
- `id`: `Long`
- `authorId`: `Long`
- `opponentId`: `Long`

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
- вызывает `OneToOnes.put`

## Зависимости
- `ServiceException` (class, references) — сервис `shared`
- `OneToOneResult` (class, imports) — сервис `one_to_one`
- `CloseOneToOneCommand` (class, imports) — сервис `one_to_one`
- `CloseOneToOneCommand` (class, references) — сервис `one_to_one`
- `OneToOneMapper` (interface, imports) — сервис `one_to_one`
- `OneToOneStatus` (enum, imports) — сервис `one_to_one`
- `OneToOneResult` (class, references) — сервис `one_to_one`
- `OneToOneMapper` (interface, references) — сервис `one_to_one`
- `ServiceException` (class, imports) — сервис `shared`
- `Interactor` (interface, imports) — сервис `shared`
- `Interactor` (interface, implements) — сервис `shared`
- `OneToOnes` (interface, imports) — сервис `shared`
- `Interactor` (interface, references) — сервис `shared`
- `OneToOnes` (interface, references) — сервис `shared`
