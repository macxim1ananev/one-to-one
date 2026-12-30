# UserRoleController

## Назначение
`class` `com.example.onetoone.presentation.UserRoleController` в сервисе `presentation`.

## Поля
- `commandBus`: `CommandBus`
- `mapper`: `UserRoleViewMapper`

## Методы
- `getAll(int,int,String,String)` → `ListView<UserRoleView>`
- `get(String)` → `UserRoleView`

## Зависимости
- `UserRoleView` (class, references) — сервис `presentation`
- `GetFilteredAndSortedUserRolesListCommand` (class, imports) — сервис `user`
- `UserRoleResultModel` (class, imports) — сервис `user`
- `ListView` (class, references) — сервис `presentation`
- `UserRoleResultModel` (class, references) — сервис `user`
- `UserRoleViewMapper` (interface, references) — сервис `presentation`
- `Permissions` (enum, imports) — сервис `user`
- `ResultModelList` (class, references) — сервис `shared`
- `UserRoleView` (class, imports) — сервис `presentation`
- `GetUserRoleByCodeCommand` (class, imports) — сервис `user`
- `CommandBus` (interface, imports) — сервис `shared`
- `ListView` (class, imports) — сервис `presentation`
- `CommandBus` (interface, references) — сервис `shared`
- `ResultModelList` (class, imports) — сервис `shared`
- `UserRoleViewMapper` (interface, imports) — сервис `presentation`

