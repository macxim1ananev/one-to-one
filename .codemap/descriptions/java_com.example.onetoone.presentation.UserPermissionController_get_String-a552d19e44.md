# get

## Назначение
Метод `get(String)` класса `UserPermissionController`.

## Возвращает
`UserPermissionResultModel`

## Поведение
- вызывает `CommandBus.execute`

## Зависимости
- `execute` (method, calls) — сервис `shared`
