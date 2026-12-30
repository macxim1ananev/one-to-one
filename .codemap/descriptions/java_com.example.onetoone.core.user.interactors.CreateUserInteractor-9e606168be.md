# CreateUser

## Назначение
Сценарий использования (`Interactor`) в сервисе `user`: регистрирует нового пользователя по email, если пользователь с таким email ещё не существует.

## Входы
- `CreateUserCommand` (`command`) — команда создания пользователя, содержит:
  - `email`: `String`
  - `password`: `String`
  - `name`: `String`
  - `surName`: `String`
  - `age`: `int`

## Выходы
- `UserResult` — результат создания пользователя, содержит:
  - `id`: `Long`
  - `email`: `String`
  - `password`: `String`
  - `name`: `String`
  - `surName`: `String`
  - `status`: `String`

## Поведение
- логирует выполнение команды (`log.info`)
- вызывает `Users.loadUserByEmail(command.getEmail())` для проверки существования пользователя
- если пользователь с таким email уже существует — бросает `ServiceException` с `USER_BY_EMAIL_ALREADY_REGISTERED` и email
- иначе:
  - преобразует команду в сущность через `UserMapper.toEntity(command)`
  - кодирует пароль через `PasswordEncoder.encode(command.getPassword())` и устанавливает его сущности
  - назначает роль через `UserRoles.getSimpleUserRole()`
  - сохраняет сущность через `Users.put(entity)`
  - возвращает результат через `UserMapper.toResult(...)`

## Зависимости
- `Users` (interface, imports/references) — сервис `shared`
- `UserRoles` (interface, imports/references) — сервис `shared`
- `UserMapper` (interface, imports/references) — сервис `user`
- `PasswordEncoder` (Spring Security, поле) — компонент кодирования паролей
- `CreateUserCommand` (class, imports/references) — сервис `user`
- `UserResult` (class, imports/references) — сервис `user`
- `ServiceException` (class, imports/references) — сервис `shared`
- `Interactor` (interface, imports/implements/references) — сервис `shared`
- `@Component`, `@RequiredArgsConstructor`, `@Slf4j` (Lombok/Spring)
