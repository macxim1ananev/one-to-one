# UserRoles

## Назначение
`interface` `com.example.onetoone.core.service.interfaces.UserRoles` в сервисе `shared`.

## Методы
- `getAll(ListFilter)` → `EntityList<UserRole>`
- `findById(Long)` → `Optional<UserRole>`
- `findByCode(String)` → `Optional<UserRole>`
- `getSimpleUserRole()` → `UserRole`

## Зависимости
- `ListFilter` (class, imports) — сервис `shared`
- `EntityList` (class, imports) — сервис `shared`
- `UserRole` (entity, imports) — сервис `user`
- `ListFilter` (class, references) — сервис `shared`
- `UserRole` (entity, references) — сервис `user`
- `EntityList` (class, references) — сервис `shared`

