# GenericSpecificationsBuilder

## Назначение
`class` `com.example.onetoone.inrastructure.output.data.criteria.GenericSpecificationsBuilder` в сервисе `inrastructure`.

## Поля
- `listFilter`: `ListFilter`

## Методы
- `build()` → `Specification<T>`
- `getSpecification(Map.Entry<String,List<SearchCriteria>>)` → `Specification<T>`
- `isRestriction(String)` → `boolean`

## Зависимости
- `ListFilter` (class, imports) — сервис `shared`
- `ListFilter` (class, references) — сервис `shared`
- `SearchCriteria` (class, imports) — сервис `shared`
- `SearchCriteria` (class, references) — сервис `shared`
- `GenericSpecification` (class, references) — сервис `inrastructure`

