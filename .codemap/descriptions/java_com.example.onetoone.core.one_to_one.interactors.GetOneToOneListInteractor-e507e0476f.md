# GetOneToOneList

## Назначение
Сценарий использования в сервисе `one_to_one`.

## Входы
- —

## Выходы
- `totalItems`: `long`
- `items`: `List<T>`

## Поведение
- вызывает `OneToOnes.getAll`

## Зависимости
- `OneToOnes` (interface, references) — сервис `shared`
- `OneToOneMapper` (interface, references) — сервис `one_to_one`
- `GetListInteractor` (class, inherits) — сервис `shared`
- `OneToOneMapper` (interface, imports) — сервис `one_to_one`
- `GetFilteredAndSortedOneToOneListCommand` (class, imports) — сервис `one_to_one`
- `Interactor` (interface, imports) — сервис `shared`
- `OneToOneResult` (class, imports) — сервис `one_to_one`
- `OneToOne` (entity, references) — сервис `one_to_one`
- `GetFilteredAndSortedOneToOneListCommand` (class, references) — сервис `one_to_one`
- `Interactor` (interface, implements) — сервис `shared`
- `OneToOneResult` (class, references) — сервис `one_to_one`
- `GetListInteractor` (class, imports) — сервис `shared`
- `ResultModelList` (class, references) — сервис `shared`
- `Interactor` (interface, references) — сервис `shared`
- `GetListInteractor` (class, references) — сервис `shared`
- `ResultModelList` (class, imports) — сервис `shared`
- `OneToOnes` (interface, imports) — сервис `shared`
- `OneToOne` (entity, imports) — сервис `one_to_one`
