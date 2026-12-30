# TechnologyModelMapper

## Назначение
`interface` `com.example.onetoone.inrastructure.output.data.mappers.TechnologyModelMapper` в сервисе `inrastructure`.

## Методы
- `toModel(Technology)` → `TechnologyModel`
- `toEntity(TechnologyModel)` → `Technology`

## Зависимости
- `TechnologyModel` (class, imports) — сервис `inrastructure`
- `Technology` (entity, imports) — сервис `technology`
- `Technology` (entity, references) — сервис `technology`
- `TechnologyModel` (class, references) — сервис `inrastructure`

