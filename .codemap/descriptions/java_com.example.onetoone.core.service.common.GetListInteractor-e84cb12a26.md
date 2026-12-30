# GetListInteractor

## Назначение
`class` `com.example.onetoone.core.service.common.GetListInteractor` в сервисе `shared`.

## Методы
- `getListFilter(GetFilteredAndSortedListCommand,Class<?>)` → `ListFilter`
- `getListFilter(GetFilteredAndSortedListCommand,Class<?>,Supplier<Stream<SearchCriteria>>)` → `ListFilter`
- `getCriteria(GetFilteredAndSortedListCommand,Supplier<Stream<SearchCriteria>>)` → `List<SearchCriteria>`

## Зависимости
- `SearchCriteria` (class, references) — сервис `shared`
- `ListFilter` (class, references) — сервис `shared`
- `GetFilteredAndSortedListCommand` (class, references) — сервис `shared`

