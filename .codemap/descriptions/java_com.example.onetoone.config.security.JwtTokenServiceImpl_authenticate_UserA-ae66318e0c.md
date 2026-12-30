# authenticate

## Назначение
Метод `authenticate(UserAuthorizationRequest)` класса `JwtTokenServiceImpl`.

## Возвращает
`JwtTokenResult`

## Поведение
- вызывает `Users.loadUserByEmail`
- вызывает `JwtTokenUtil.generateAccessToken`
- вызывает `JwtTokenUtil.generateRefreshToken`

## Зависимости
- `generateRefreshToken` (method, calls) — сервис `config`
- `generateAccessToken` (method, calls) — сервис `config`
- `loadUserByEmail` (method, calls) — сервис `shared`
