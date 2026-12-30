# UserRolesAdapter

## Назначение
`class` `com.example.onetoone.inrastructure.output.data.adapters.UserRolesAdapter` в сервисе `inrastructure`.

## Поля
- `repository`: `UserRoleRepository`
- `mapper`: `UserRoleModelMapper`

## Методы
- `getAll(ListFilter)` → `EntityList<UserRole>`
- `findById(Long)` → `Optional<UserRole>`
- `findByCode(String)` → `Optional<UserRole>`
- `getSimpleUserRole()` → `UserRole`

## Зависимости
- `EntityList` (class, references) — сервис `shared`
- `UserRoles` (interface, imports) — сервис `shared`
- `UserRole` (entity, references) — сервис `user`
- `UserRoleModelMapper` (interface, references) — сервис `inrastructure`
- `FilteringAndSortingAdapter` (class, imports) — сервис `inrastructure`
- `UserRoleModel` (class, references) — сервис `inrastructure`
- `UserRoles` (interface, implements) — сервис `shared`
- `UserRole` (entity, imports) — сервис `user`
- `UserRoleModelMapper` (interface, imports) — сервис `inrastructure`
- `UserRoleRepository` (interface, references) — сервис `inrastructure`
- `UserRoleModel` (class, imports) — сервис `inrastructure`
- `UserRoles` (interface, references) — сервис `shared`
- `ListFilter` (class, imports) — сервис `shared`
- `FilteringAndSortingAdapter` (class, inherits) — сервис `inrastructure`
- `ListFilter` (class, references) — сервис `shared`
- `FilteringAndSortingAdapter` (class, references) — сервис `inrastructure`
- `EntityList` (class, imports) — сервис `shared`
- `UserRoleRepository` (interface, imports) — сервис `inrastructure`
- `ServiceException` (class, imports) — сервис `shared`
- `ServiceException` (class, references) — сервис `shared`
- `Roles` (enum, imports) — сервис `user`

