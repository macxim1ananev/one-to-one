# oneTimeAuthorization

## Назначение
Метод `oneTimeAuthorization(UserAuthorizationRequest)` класса `AuthorizationController`.

## Возвращает
`ResponseEntity<JwtTokenView>`

## Поведение
- вызывает `JwtTokenService.authenticate`

## Зависимости
- `authenticate` (method, calls) — сервис `config`
