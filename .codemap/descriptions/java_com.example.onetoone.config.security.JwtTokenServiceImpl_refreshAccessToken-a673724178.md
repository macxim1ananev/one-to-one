# refreshAccessToken

## Назначение
Метод `refreshAccessToken(String)` класса `JwtTokenServiceImpl`.

## Возвращает
`JwtTokenResult`

## Поведение
- вызывает `JwtTokenUtil.getEmailFromRefreshToken`
- вызывает `JwtTokenUtil.isValidRefreshToken`
- вызывает `Users.loadUserByEmail`
- вызывает `JwtTokenUtil.generateAccessToken`
- вызывает `JwtTokenUtil.generateRefreshToken`

## Зависимости
- `generateAccessToken` (method, calls) — сервис `config`
- `isValidRefreshToken` (method, calls) — сервис `config`
- `loadUserByEmail` (method, calls) — сервис `shared`
- `generateRefreshToken` (method, calls) — сервис `config`
- `getEmailFromRefreshToken` (method, calls) — сервис `config`
