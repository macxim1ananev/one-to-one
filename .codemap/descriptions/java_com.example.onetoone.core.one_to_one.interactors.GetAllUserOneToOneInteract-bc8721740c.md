# GetAllUserOneToOne

## Назначение
Сценарий использования в сервисе `one_to_one`.

## Входы
- `id`: `Long`

## Выходы
- `totalItems`: `long`
- `items`: `List<T>`

## Поведение
- вызывает `OneToOnes.getAllUserOneToOne`

## Зависимости
- `OneToOneResult` (class, references) — сервис `one_to_one`
- `OneToOnes` (interface, references) — сервис `shared`
- `OneToOneMapper` (interface, imports) — сервис `one_to_one`
- `EntityList` (class, imports) — сервис `shared`
- `Interactor` (interface, references) — сервис `shared`
- `OneToOne` (entity, imports) — сервис `one_to_one`
- `OneToOne` (entity, references) — сервис `one_to_one`
- `GetAllUserOneToOneCommand` (class, references) — сервис `one_to_one`
- `GetAllUserOneToOneCommand` (class, imports) — сервис `one_to_one`
- `OneToOneResult` (class, imports) — сервис `one_to_one`
- `ResultModelList` (class, references) — сервис `shared`
- `Interactor` (interface, implements) — сервис `shared`
- `OneToOneMapper` (interface, references) — сервис `one_to_one`
- `ResultModelList` (class, imports) — сервис `shared`
- `EntityList` (class, references) — сервис `shared`
- `Interactor` (interface, imports) — сервис `shared`
- `OneToOnes` (interface, imports) — сервис `shared`
