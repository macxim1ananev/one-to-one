# toPredicate

## Назначение
Метод `toPredicate(Root<T>,CriteriaQuery<?>,CriteriaBuilder)` класса `GenericSpecification`.

## Возвращает
`Predicate`

## Поведение
- вызывает `GenericSpecification.getPath`
- вызывает `GenericSpecification.getValue`

## Зависимости
- `getValue` (method, calls) — сервис `inrastructure`
- `getPath` (method, calls) — сервис `inrastructure`
