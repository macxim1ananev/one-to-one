# OneToOnes

## Назначение
`interface` `com.example.onetoone.core.service.interfaces.OneToOnes` в сервисе `shared`.

## Методы
- `put(OneToOne)` → `OneToOne`
- `get(long)` → `Optional<OneToOne>`
- `getAll(ListFilter)` → `EntityList<OneToOne>`
- `getCountByUserId(Long)` → `Integer`
- `getAllUserOneToOne(Long)` → `EntityList<OneToOne>`
- `delete(OneToOne)` → `void`
- `getAllOpen(Integer)` → `EntityList<OneToOne>`
- `getAllUserOpenOneToOne(Long)` → `EntityList<OneToOne>`

## Зависимости
- `EntityList` (class, references) — сервис `shared`
- `ListFilter` (class, references) — сервис `shared`
- `OneToOne` (entity, references) — сервис `one_to_one`
- `EntityList` (class, imports) — сервис `shared`
- `ListFilter` (class, imports) — сервис `shared`
- `OneToOne` (entity, imports) — сервис `one_to_one`

