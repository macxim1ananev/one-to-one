# TechnologyAdapter

## Назначение
`class` `com.example.onetoone.inrastructure.output.data.adapters.TechnologyAdapter` в сервисе `inrastructure`.

## Поля
- `repository`: `TechnologyRepository`
- `mapper`: `TechnologyModelMapper`

## Методы
- `put(Technology)` → `Technology`
- `getAll(ListFilter)` → `EntityList<Technology>`
- `get(Long)` → `Optional<Technology>`

## Зависимости
- `FilteringAndSortingAdapter` (class, inherits) — сервис `inrastructure`
- `TechnologyModelMapper` (interface, imports) — сервис `inrastructure`
- `TechnologyModelMapper` (interface, references) — сервис `inrastructure`
- `Technology` (entity, imports) — сервис `technology`
- `FilteringAndSortingAdapter` (class, imports) — сервис `inrastructure`
- `ListFilter` (class, references) — сервис `shared`
- `TechnologyRepository` (interface, imports) — сервис `inrastructure`
- `Technologies` (interface, implements) — сервис `shared`
- `FilteringAndSortingAdapter` (class, references) — сервис `inrastructure`
- `TechnologyRepository` (interface, references) — сервис `inrastructure`
- `EntityList` (class, references) — сервис `shared`
- `Technologies` (interface, references) — сервис `shared`
- `Technology` (entity, references) — сервис `technology`
- `Technologies` (interface, imports) — сервис `shared`
- `TechnologyModel` (class, imports) — сервис `inrastructure`
- `ListFilter` (class, imports) — сервис `shared`
- `EntityList` (class, imports) — сервис `shared`
- `TechnologyModel` (class, references) — сервис `inrastructure`

