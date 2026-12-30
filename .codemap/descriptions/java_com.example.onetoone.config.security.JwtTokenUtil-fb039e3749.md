# JwtTokenUtil

## Назначение
`class` `com.example.onetoone.config.security.JwtTokenUtil` в сервисе `config`.

## Поля
- `jwtAccessSecret`: `String`
- `jwtRefreshSecret`: `String`
- `jwtExpirationAccessTokenInMin`: `Integer`
- `jwtExpirationRefreshTokenInMin`: `Integer`

## Методы
- `<init>(String,String,int,int)`
- `generateAccessToken(User)` → `String`
- `generateRefreshToken(User)` → `String`
- `validateAccessToken(String)` → `boolean`
- `isValidRefreshToken(String)` → `boolean`
- `getEmailFromToken(String)` → `String`
- `getEmailFromRefreshToken(String)` → `String`
- `getAccessClaims(String)` → `Claims`
- `getRefreshClaims(String)` → `Claims`
- `validateToken(String,String)` → `boolean`
- `getClaims(String,String)` → `Claims`

## Зависимости
- `User` (entity, references) — сервис `user`
- `User` (entity, imports) — сервис `user`

