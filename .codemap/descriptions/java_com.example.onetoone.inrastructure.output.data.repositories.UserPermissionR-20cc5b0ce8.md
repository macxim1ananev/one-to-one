# UserPermissionRepository

## Назначение
`interface` `com.example.onetoone.inrastructure.output.data.repositories.UserPermissionRepository` в сервисе `inrastructure`.

## Методы
- `findAll(Specification<UserPermissionModel>,Pageable)` → `Page<UserPermissionModel>`
- `findByCode(String)` → `Optional<UserPermissionModel>`
- `findByRolesCode(String)` → `Set<UserPermissionModel>`

## Зависимости
- `UserPermissionModel` (class, imports) — сервис `inrastructure`
- `UserPermissionModel` (class, references) — сервис `inrastructure`

