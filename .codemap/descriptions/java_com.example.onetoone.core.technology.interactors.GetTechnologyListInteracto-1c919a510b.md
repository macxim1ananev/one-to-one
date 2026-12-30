# execute

## Назначение
Метод `execute(GetFilteredAndSortedTechnologyListCommand)` класса `GetTechnologyList`.

## Возвращает
`ResultModelList<TechnologyResult>`

## Поведение
- вызывает `Technologies.getAll`

## Зависимости
- `getAll` (method, calls) — сервис `shared`
