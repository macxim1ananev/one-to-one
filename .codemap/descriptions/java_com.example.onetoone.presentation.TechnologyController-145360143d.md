# TechnologyController

## Назначение
`class` `com.example.onetoone.presentation.TechnologyController` в сервисе `presentation`.

## Поля
- `mapper`: `TechnologyViewMapper`
- `commandBus`: `CommandBus`

## Методы
- `add(AddTechnologyRequest)` → `TechnologyView`
- `get(Long)` → `TechnologyView`
- `getAll(int,int,String,String)` → `ListView<TechnologyView>`

## Зависимости
- `GetFilteredAndSortedTechnologyListCommand` (class, imports) — сервис `technology`
- `TechnologyViewMapper` (interface, references) — сервис `presentation`
- `ListView` (class, references) — сервис `presentation`
- `CommandBus` (interface, references) — сервис `shared`
- `TechnologyView` (class, references) — сервис `presentation`
- `TechnologyResult` (class, references) — сервис `technology`
- `TechnologyView` (class, imports) — сервис `presentation`
- `AddTechnologyRequest` (class, imports) — сервис `presentation`
- `ListView` (class, imports) — сервис `presentation`
- `CommandBus` (interface, imports) — сервис `shared`
- `TechnologyViewMapper` (interface, imports) — сервис `presentation`
- `ResultModelList` (class, imports) — сервис `shared`
- `AddTechnologyCommand` (class, imports) — сервис `technology`
- `TechnologyResult` (class, imports) — сервис `technology`
- `AddTechnologyRequest` (class, references) — сервис `presentation`
- `ResultModelList` (class, references) — сервис `shared`
- `GetTechnologyCommand` (class, imports) — сервис `technology`
- `Permissions` (enum, imports) — сервис `user`

