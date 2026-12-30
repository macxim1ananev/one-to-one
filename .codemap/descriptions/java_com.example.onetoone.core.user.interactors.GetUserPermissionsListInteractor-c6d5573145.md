# execute

## Назначение
Метод `execute(GetFilteredAndSortedUserPermissionsListCommand)` класса `GetUserPermissionsListInteractor`.

## Возвращает
`ResultModelList<UserPermissionResultModel>`

## Поведение
- вызывает `UserPermissions.getAll`

## Зависимости
- `getAll` (method, calls) — сервис `shared`
