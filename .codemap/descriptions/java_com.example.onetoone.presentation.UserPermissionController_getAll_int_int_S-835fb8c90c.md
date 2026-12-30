# getAll

## Назначение
Метод `getAll(int,int,String,String)` класса `UserPermissionController`.

## Возвращает
`ListView<UserPermissionResultModel>`

## Поведение
- вызывает `CommandBus.execute`

## Зависимости
- `execute` (method, calls) — сервис `shared`
