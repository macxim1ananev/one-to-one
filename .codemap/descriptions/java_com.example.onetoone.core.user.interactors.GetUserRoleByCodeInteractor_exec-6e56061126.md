# execute

## Назначение
Метод `execute(GetUserRoleByCodeCommand)` класса `GetUserRoleByCode`.

## Возвращает
`UserRoleResultModel`

## Поведение
- вызывает `UserRoles.findByCode`
- вызывает `UserRoleMapper.toModel`

## Зависимости
- `toModel` (method, calls) — сервис `user`
- `findByCode` (method, calls) — сервис `shared`
