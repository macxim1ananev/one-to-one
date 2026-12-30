# DeleteOneToOne

## Назначение
Сценарий использования в сервисе `one_to_one`.

## Входы
- `id`: `Long`

## Выходы
- —

## Поведение
- вызывает `OneToOnes.get`
- вызывает `OneToOnes.delete`

## Зависимости
- `DeleteOneToOneCommand` (class, imports) — сервис `one_to_one`
- `OneToOneMapper` (interface, references) — сервис `one_to_one`
- `OneToOneStatus` (enum, imports) — сервис `one_to_one`
- `ServiceException` (class, imports) — сервис `shared`
- `OneToOnes` (interface, references) — сервис `shared`
- `ServiceException` (class, references) — сервис `shared`
- `OneToOneMapper` (interface, imports) — сервис `one_to_one`
- `Interactor` (interface, references) — сервис `shared`
- `Technologies` (interface, imports) — сервис `shared`
- `DeleteOneToOneCommand` (class, references) — сервис `one_to_one`
- `Technologies` (interface, references) — сервис `shared`
- `Interactor` (interface, imports) — сервис `shared`
- `OneToOnes` (interface, imports) — сервис `shared`
- `Interactor` (interface, implements) — сервис `shared`
