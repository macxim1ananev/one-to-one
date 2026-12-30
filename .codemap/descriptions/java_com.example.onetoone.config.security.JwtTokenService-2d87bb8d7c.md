# JwtTokenService

## Назначение
`interface` `com.example.onetoone.config.security.JwtTokenService` в сервисе `config`.

## Методы
- `authenticate(UserAuthorizationRequest)` → `JwtTokenResult`
- `refreshAccessToken(String)` → `JwtTokenResult`

## Зависимости
- `UserAuthorizationRequest` (class, imports) — сервис `presentation`
- `JwtTokenResult` (class, references) — сервис `config`
- `RefreshJwtTokenRequest` (class, imports) — сервис `presentation`
- `JwtTokenView` (class, imports) — сервис `presentation`
- `UserAuthorizationRequest` (class, references) — сервис `presentation`

