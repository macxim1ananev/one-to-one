# getPageable

## Назначение
Метод `getPageable(ListFilter)` класса `FilteringAndSortingAdapter`.

## Возвращает
`Pageable`

## Поведение
- вызывает `ListFilter.getDirection`
- вызывает `FilteringAndSortingAdapter.getSortedBy`

## Зависимости
- `getDirection` (method, calls) — сервис `shared`
- `getSortedBy` (method, calls) — сервис `inrastructure`
