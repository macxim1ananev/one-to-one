# AuthorizationController

## Назначение
`class` `com.example.onetoone.presentation.AuthorizationController` в сервисе `presentation`.

## Поля
- `jwtTokenService`: `JwtTokenService`

## Методы
- `oneTimeAuthorization(UserAuthorizationRequest)` → `ResponseEntity<JwtTokenView>`
- `refreshJwtToken(String)` → `ResponseEntity<JwtTokenView>`

## Зависимости
- `JwtTokenService` (interface, imports) — сервис `config`
- `UserAuthorizationRequest` (class, references) — сервис `presentation`
- `UserAuthorizationRequest` (class, imports) — сервис `presentation`
- `JwtTokenView` (class, references) — сервис `presentation`
- `JwtTokenView` (class, imports) — сервис `presentation`
- `JwtTokenService` (interface, references) — сервис `config`

