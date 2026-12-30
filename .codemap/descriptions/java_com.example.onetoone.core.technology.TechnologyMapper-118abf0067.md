# TechnologyMapper

## Назначение
`interface` `com.example.onetoone.core.technology.TechnologyMapper` в сервисе `technology`.

## Методы
- `toEntity(AddTechnologyCommand)` → `Technology`
- `toResult(Technology)` → `TechnologyResult`

## Зависимости
- `AddTechnologyCommand` (class, references) — сервис `technology`
- `TechnologyResult` (class, references) — сервис `technology`
- `AddTechnologyCommand` (class, imports) — сервис `technology`
- `Technology` (entity, references) — сервис `technology`
- `Technology` (entity, imports) — сервис `technology`
- `TechnologyResult` (class, imports) — сервис `technology`

