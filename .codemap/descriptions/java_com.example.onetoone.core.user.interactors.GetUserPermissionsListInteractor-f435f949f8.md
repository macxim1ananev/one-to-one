# GetUserPermissionsListInteractor

## Назначение
`class` `com.example.onetoone.core.user.interactors.GetUserPermissionsListInteractor` в сервисе `user`.

## Поля
- `userPermissions`: `UserPermissions`
- `mapper`: `UserPermissionsMapper`

## Методы
- `execute(GetFilteredAndSortedUserPermissionsListCommand)` → `ResultModelList<UserPermissionResultModel>`

## Зависимости
- `GetListInteractor` (class, imports) — сервис `shared`
- `GetFilteredAndSortedUserPermissionsListCommand` (class, imports) — сервис `user`
- `UserPermissionsMapper` (interface, imports) — сервис `user`
- `UserPermissionResultModel` (class, references) — сервис `user`
- `UserPermissions` (interface, imports) — сервис `shared`
- `UserPermissionResultModel` (class, imports) — сервис `user`
- `Interactor` (interface, imports) — сервис `shared`
- `UserPermission` (entity, references) — сервис `user`
- `GetListInteractor` (class, inherits) — сервис `shared`
- `ResultModelList` (class, imports) — сервис `shared`
- `GetFilteredAndSortedUserPermissionsListCommand` (class, references) — сервис `user`
- `UserPermissions` (interface, references) — сервис `shared`
- `UserPermissionsMapper` (interface, references) — сервис `user`
- `GetListInteractor` (class, references) — сервис `shared`
- `UserPermission` (entity, imports) — сервис `user`
- `ResultModelList` (class, references) — сервис `shared`
- `Interactor` (interface, references) — сервис `shared`

