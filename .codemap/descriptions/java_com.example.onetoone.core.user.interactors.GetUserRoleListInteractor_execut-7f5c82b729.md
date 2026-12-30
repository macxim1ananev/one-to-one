# execute

## Назначение
Метод `execute(GetFilteredAndSortedUserRolesListCommand)` класса `GetUserRoleList`.

## Возвращает
`ResultModelList<UserRoleResultModel>`

## Поведение
- вызывает `UserRoles.getAll`

## Зависимости
- `getAll` (method, calls) — сервис `shared`
