# GenericSpecification

## Назначение
`class` `com.example.onetoone.inrastructure.output.data.criteria.GenericSpecification` в сервисе `inrastructure`.

## Поля
- `criteria`: `SearchCriteria`
- `type`: `Class<?>`

## Методы
- `<init>(SearchCriteria,Class<?>)`
- `toPredicate(Root<T>,CriteriaQuery<?>,CriteriaBuilder)` → `Predicate`
- `getValue()` → `Comparable`
- `getPath(Root<T>)` → `Expression`
- `searchField(String)` → `Field`
- `searchField(String,Class<?>)` → `Field`
- `getAllFields(Class<?>)` → `List<Field>`

## Зависимости
- `SearchCriteria` (class, references) — сервис `shared`
- `SearchCriteria` (class, imports) — сервис `shared`

