# OneToOneAdapter

## Назначение
`class` `com.example.onetoone.inrastructure.output.data.adapters.OneToOneAdapter` в сервисе `inrastructure`.

## Поля
- `repository`: `OneToOneRepository`
- `mapper`: `OneToOneModelMapper`

## Методы
- `put(OneToOne)` → `OneToOne`
- `get(long)` → `Optional<OneToOne>`
- `getAll(ListFilter)` → `EntityList<OneToOne>`
- `delete(OneToOne)` → `void`
- `getAllUserOneToOne(Long)` → `EntityList<OneToOne>`
- `getCountByUserId(Long)` → `Integer`
- `getAllOpen(Integer)` → `EntityList<OneToOne>`
- `getAllUserOpenOneToOne(Long)` → `EntityList<OneToOne>`

## Зависимости
- `OneToOneModelMapper` (interface, imports) — сервис `inrastructure`
- `EntityList` (class, references) — сервис `shared`
- `OneToOnes` (interface, imports) — сервис `shared`
- `OneToOneModel` (class, references) — сервис `inrastructure`
- `OneToOneRepository` (interface, references) — сервис `inrastructure`
- `OneToOneRepository` (interface, imports) — сервис `inrastructure`
- `EntityList` (class, imports) — сервис `shared`
- `OneToOnes` (interface, references) — сервис `shared`
- `FilteringAndSortingAdapter` (class, inherits) — сервис `inrastructure`
- `OneToOneModel` (class, imports) — сервис `inrastructure`
- `OneToOne` (entity, references) — сервис `one_to_one`
- `OneToOneModelMapper` (interface, references) — сервис `inrastructure`
- `OneToOne` (entity, imports) — сервис `one_to_one`
- `OneToOnes` (interface, implements) — сервис `shared`
- `ListFilter` (class, references) — сервис `shared`
- `FilteringAndSortingAdapter` (class, imports) — сервис `inrastructure`
- `ListFilter` (class, imports) — сервис `shared`
- `FilteringAndSortingAdapter` (class, references) — сервис `inrastructure`
- `OneToOneStatus` (enum, imports) — сервис `one_to_one`

