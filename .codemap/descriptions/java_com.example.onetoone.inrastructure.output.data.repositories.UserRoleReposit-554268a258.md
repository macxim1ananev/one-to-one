# UserRoleRepository

## Назначение
`interface` `com.example.onetoone.inrastructure.output.data.repositories.UserRoleRepository` в сервисе `inrastructure`.

## Методы
- `findAll(Specification<UserRoleModel>,Pageable)` → `Page<UserRoleModel>`
- `findByCode(String)` → `Optional<UserRoleModel>`

## Зависимости
- `UserRoleModel` (class, references) — сервис `inrastructure`
- `UserRoleModel` (class, imports) — сервис `inrastructure`

