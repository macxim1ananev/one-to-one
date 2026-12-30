# GetFilteredAndSortedListCommand

## Назначение
`class` `com.example.onetoone.core.service.common.GetFilteredAndSortedListCommand` в сервисе `shared`.

## Поля
- `page`: `Integer`
- `size`: `Integer`
- `sort`: `String`
- `criteria`: `Set<SearchCriteria>`

## Зависимости
- `SearchCriteria` (class, references) — сервис `shared`
- `Command` (interface, implements) — сервис `shared`
- `Command` (interface, references) — сервис `shared`
- `Command` (interface, imports) — сервис `shared`

