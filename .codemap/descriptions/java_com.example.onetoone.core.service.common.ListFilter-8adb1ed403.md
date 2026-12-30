# ListFilter

## Назначение
`class` `com.example.onetoone.core.service.common.ListFilter` в сервисе `shared`.

## Поля
- `ASC`: `String`
- `DESC`: `String`
- `page`: `Integer`
- `size`: `Integer`
- `sortBy`: `String`
- `direction`: `String`
- `criteria`: `List<SearchCriteria>`
- `type`: `Class<?>`

## Методы
- `getDirection(String)` → `String`
- `getSortBy(String)` → `String`

## Зависимости
- `SearchCriteria` (class, references) — сервис `shared`

