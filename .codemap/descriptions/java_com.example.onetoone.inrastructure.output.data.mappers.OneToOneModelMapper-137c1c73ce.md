# OneToOneModelMapper

## Назначение
`interface` `com.example.onetoone.inrastructure.output.data.mappers.OneToOneModelMapper` в сервисе `inrastructure`.

## Методы
- `toModel(OneToOne)` → `OneToOneModel`
- `toEntity(OneToOneModel)` → `OneToOne`

## Зависимости
- `OneToOneStatus` (enum, imports) — сервис `one_to_one`
- `OneToOne` (entity, references) — сервис `one_to_one`
- `OneToOneModel` (class, imports) — сервис `inrastructure`
- `OneToOneModel` (class, references) — сервис `inrastructure`
- `OneToOne` (entity, imports) — сервис `one_to_one`
- `OneToOneStatus` (enum, references) — сервис `one_to_one`

