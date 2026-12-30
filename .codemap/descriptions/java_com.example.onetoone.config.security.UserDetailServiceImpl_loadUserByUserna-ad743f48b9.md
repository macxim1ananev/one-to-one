# loadUserByUsername

## Назначение
Метод `loadUserByUsername(String)` класса `UserDetailServiceImpl`.

## Возвращает
`UserDetails`

## Поведение
- вызывает `Users.loadUserByEmail`
- вызывает `UserPermissions.findByRoleCode`

## Зависимости
- `findByRoleCode` (method, calls) — сервис `shared`
- `loadUserByEmail` (method, calls) — сервис `shared`
