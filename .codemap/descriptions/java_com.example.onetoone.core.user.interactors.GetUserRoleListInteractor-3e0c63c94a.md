# GetUserRoleList

## Назначение
Сценарий использования в сервисе `user`.

## Входы
- —

## Выходы
- `totalItems`: `long`
- `items`: `List<T>`

## Поведение
- вызывает `UserRoles.getAll`

## Зависимости
- `GetFilteredAndSortedUserRolesListCommand` (class, references) — сервис `user`
- `UserRoleMapper` (mapper, references) — сервис `user`
- `Interactor` (interface, imports) — сервис `shared`
- `GetListInteractor` (class, imports) — сервис `shared`
- `Interactor` (interface, references) — сервис `shared`
- `Interactor` (interface, implements) — сервис `shared`
- `GetFilteredAndSortedUserRolesListCommand` (class, imports) — сервис `user`
- `UserRoles` (interface, imports) — сервис `shared`
- `UserRoleMapper` (mapper, imports) — сервис `user`
- `ResultModelList` (class, references) — сервис `shared`
- `UserRole` (entity, references) — сервис `user`
- `UserRoleResultModel` (class, references) — сервис `user`
- `UserRoleResultModel` (class, imports) — сервис `user`
- `GetListInteractor` (class, references) — сервис `shared`
- `ResultModelList` (class, imports) — сервис `shared`
- `UserRoles` (interface, references) — сервис `shared`
- `UserRole` (entity, imports) — сервис `user`
- `GetListInteractor` (class, inherits) — сервис `shared`
