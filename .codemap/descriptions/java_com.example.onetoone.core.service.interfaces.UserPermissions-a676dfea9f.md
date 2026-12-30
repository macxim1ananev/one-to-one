# UserPermissions

## Назначение
`interface` `com.example.onetoone.core.service.interfaces.UserPermissions` в сервисе `shared`.

## Методы
- `getAll(ListFilter)` → `EntityList<UserPermission>`
- `findById(Long)` → `Optional<UserPermission>`
- `findByCode(String)` → `Optional<UserPermission>`
- `findByRoleCode(String)` → `Set<UserPermission>`

## Зависимости
- `EntityList` (class, references) — сервис `shared`
- `ListFilter` (class, imports) — сервис `shared`
- `ListFilter` (class, references) — сервис `shared`
- `UserPermission` (entity, references) — сервис `user`
- `UserPermission` (entity, imports) — сервис `user`
- `EntityList` (class, imports) — сервис `shared`

