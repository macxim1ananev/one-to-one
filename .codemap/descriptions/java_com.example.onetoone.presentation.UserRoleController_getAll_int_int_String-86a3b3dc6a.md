# getAll

## Назначение
Метод `getAll(int,int,String,String)` класса `UserRoleController`.

## Возвращает
`ListView<UserRoleView>`

## Поведение
- вызывает `CommandBus.execute`

## Зависимости
- `execute` (method, calls) — сервис `shared`
