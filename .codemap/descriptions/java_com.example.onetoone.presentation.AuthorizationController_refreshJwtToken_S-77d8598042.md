# refreshJwtToken

## Назначение
Метод `refreshJwtToken(String)` класса `AuthorizationController`.

## Возвращает
`ResponseEntity<JwtTokenView>`

## Поведение
- вызывает `JwtTokenService.refreshAccessToken`

## Зависимости
- `refreshAccessToken` (method, calls) — сервис `config`
