# getSimpleUserRole

## Назначение
Метод `getSimpleUserRole()` класса `UserRolesAdapter`.

## Возвращает
`UserRole`

## Поведение
- вызывает `UserRoleRepository.findByCode`

## Зависимости
- `findByCode` (method, calls) — сервис `inrastructure`
