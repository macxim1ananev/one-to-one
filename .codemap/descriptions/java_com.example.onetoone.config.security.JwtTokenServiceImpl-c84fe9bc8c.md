# JwtTokenServiceImpl

## Назначение
`class` `com.example.onetoone.config.security.JwtTokenServiceImpl` в сервисе `config`.

## Поля
- `authenticationManager`: `AuthenticationManager`
- `users`: `Users`
- `jwtUtils`: `JwtTokenUtil`

## Методы
- `authenticate(UserAuthorizationRequest)` → `JwtTokenResult`
- `refreshAccessToken(String)` → `JwtTokenResult`

## Зависимости
- `UserAuthorizationRequest` (class, references) — сервис `presentation`
- `JwtTokenView` (class, imports) — сервис `presentation`
- `RefreshJwtTokenRequest` (class, imports) — сервис `presentation`
- `ServiceException` (class, imports) — сервис `shared`
- `Users` (interface, references) — сервис `shared`
- `ServiceException` (class, references) — сервис `shared`
- `Users` (interface, imports) — сервис `shared`
- `JwtTokenUtil` (class, references) — сервис `config`
- `JwtTokenResult` (class, references) — сервис `config`
- `JwtTokenService` (interface, implements) — сервис `config`
- `JwtTokenService` (interface, references) — сервис `config`
- `UserAuthorizationRequest` (class, imports) — сервис `presentation`

