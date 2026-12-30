# getAll

## Назначение
Метод `getAll(ListFilter)` класса `UserRolesAdapter`.

## Возвращает
`EntityList<UserRole>`

## Поведение
- вызывает `UserRoleRepository.findAll`

## Зависимости
- `findAll` (method, calls) — сервис `inrastructure`
