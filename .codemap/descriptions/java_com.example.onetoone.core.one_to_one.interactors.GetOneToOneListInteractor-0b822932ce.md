# execute

## Назначение
Метод `execute(GetFilteredAndSortedOneToOneListCommand)` класса `GetOneToOneList`.

## Возвращает
`ResultModelList<OneToOneResult>`

## Поведение
- вызывает `OneToOnes.getAll`

## Зависимости
- `getAll` (method, calls) — сервис `shared`
