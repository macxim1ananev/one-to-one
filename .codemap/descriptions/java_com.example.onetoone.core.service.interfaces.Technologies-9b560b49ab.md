# Technologies

## Назначение
`interface` `com.example.onetoone.core.service.interfaces.Technologies` в сервисе `shared`.

## Методы
- `put(Technology)` → `Technology`
- `get(Long)` → `Optional<Technology>`
- `getAll(ListFilter)` → `EntityList<Technology>`

## Зависимости
- `ListFilter` (class, references) — сервис `shared`
- `ListFilter` (class, imports) — сервис `shared`
- `Technology` (entity, imports) — сервис `technology`
- `Technology` (entity, references) — сервис `technology`
- `EntityList` (class, imports) — сервис `shared`
- `EntityList` (class, references) — сервис `shared`

