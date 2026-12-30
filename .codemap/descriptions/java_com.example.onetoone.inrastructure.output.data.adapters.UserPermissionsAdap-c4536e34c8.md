# getAll

## Назначение
Метод `getAll(ListFilter)` класса `UserPermissionsAdapter`.

## Возвращает
`EntityList<UserPermission>`

## Поведение
- вызывает `UserPermissionRepository.findAll`

## Зависимости
- `findAll` (method, calls) — сервис `inrastructure`
