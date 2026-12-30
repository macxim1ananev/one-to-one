# user

## Назначение
Сервис `user` — смысловая группа блоков, выделенная по структуре проекта.

## Состав
- Сценарии: `CreateUser`, `GetUser`, `GetUserPermissionsByCode`, `GetUserRoleByCode`, `GetUserRoleList`, `PreRegistrationUser`, `UserRegistration`
- Классы/модули: `CreateUserCommand`, `GetFilteredAndSortedUserPermissionsListCommand`, `GetFilteredAndSortedUserRolesListCommand`, `GetUserCommand`, `GetUserPermissionByCodeCommand`, `GetUserRoleByCodeCommand`, `PreRegistrationUserCommand`, `UserRegistrationCommand`, `GetUserPermissionsListInteractor`, `PreRegistrationUserResult`, `UserPermissionResultModel`, `UserRegistrationResult`, `UserResult`, `UserRoleResultModel`, `User`, `UserPermission`, `UserRole`, `UserRolePermission`, `VerificationToken`, `UserMapper`, `UserPermissionsMapper`, `Permissions`, `Roles`, `UserStatus`, `UserRoleMapper`
- Методов: 21

## Связи
- сервис `shared`
