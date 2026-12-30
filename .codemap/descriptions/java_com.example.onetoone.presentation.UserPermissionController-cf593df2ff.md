# UserPermissionController

## Назначение
`class` `com.example.onetoone.presentation.UserPermissionController` в сервисе `presentation`.

## Поля
- `commandBus`: `CommandBus`

## Методы
- `getAll(int,int,String,String)` → `ListView<UserPermissionResultModel>`
- `get(String)` → `UserPermissionResultModel`

## Зависимости
- `UserPermissionResultModel` (class, imports) — сервис `user`
- `CommandBus` (interface, imports) — сервис `shared`
- `GetFilteredAndSortedUserPermissionsListCommand` (class, imports) — сервис `user`
- `UserPermissionResultModel` (class, references) — сервис `user`
- `Permissions` (enum, imports) — сервис `user`
- `ResultModelList` (class, references) — сервис `shared`
- `CommandBus` (interface, references) — сервис `shared`
- `ListView` (class, imports) — сервис `presentation`
- `ListView` (class, references) — сервис `presentation`
- `GetUserPermissionByCodeCommand` (class, imports) — сервис `user`
- `ResultModelList` (class, imports) — сервис `shared`

