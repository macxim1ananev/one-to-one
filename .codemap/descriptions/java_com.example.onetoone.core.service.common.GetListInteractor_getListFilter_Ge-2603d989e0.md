# getListFilter

## Назначение
Метод `getListFilter(GetFilteredAndSortedListCommand,Class<?>,Supplier<Stream<SearchCriteria>>)` класса `GetListInteractor`.

## Возвращает
`ListFilter`

## Поведение
- вызывает `GetListInteractor.getCriteria`
- вызывает `ListFilter.getSortBy`
- вызывает `ListFilter.getDirection`

## Зависимости
- `getCriteria` (method, calls) — сервис `shared`
- `getSortBy` (method, calls) — сервис `shared`
- `getDirection` (method, calls) — сервис `shared`
