# UserPermissionsAdapter

## Назначение
`class` `com.example.onetoone.inrastructure.output.data.adapters.UserPermissionsAdapter` в сервисе `inrastructure`.

## Поля
- `repository`: `UserPermissionRepository`
- `mapper`: `UserPermissionModelMapper`

## Методы
- `getAll(ListFilter)` → `EntityList<UserPermission>`
- `findById(Long)` → `Optional<UserPermission>`
- `findByCode(String)` → `Optional<UserPermission>`
- `findByRoleCode(String)` → `Set<UserPermission>`

## Зависимости
- `UserPermissionRepository` (interface, imports) — сервис `inrastructure`
- `EntityList` (class, references) — сервис `shared`
- `UserPermissionModelMapper` (interface, references) — сервис `inrastructure`
- `FilteringAndSortingAdapter` (class, references) — сервис `inrastructure`
- `ListFilter` (class, imports) — сервис `shared`
- `UserPermissions` (interface, imports) — сервис `shared`
- `UserPermissionModel` (class, imports) — сервис `inrastructure`
- `UserPermission` (entity, imports) — сервис `user`
- `UserPermissionModel` (class, references) — сервис `inrastructure`
- `ListFilter` (class, references) — сервис `shared`
- `FilteringAndSortingAdapter` (class, inherits) — сервис `inrastructure`
- `UserPermissionModelMapper` (interface, imports) — сервис `inrastructure`
- `UserPermission` (entity, references) — сервис `user`
- `EntityList` (class, imports) — сервис `shared`
- `UserPermissionRepository` (interface, references) — сервис `inrastructure`
- `FilteringAndSortingAdapter` (class, imports) — сервис `inrastructure`
- `UserPermissions` (interface, references) — сервис `shared`
- `UserPermissions` (interface, implements) — сервис `shared`

