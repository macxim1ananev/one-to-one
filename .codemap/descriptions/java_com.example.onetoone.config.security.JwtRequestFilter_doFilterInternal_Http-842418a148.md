# doFilterInternal

## Назначение
Метод `doFilterInternal(HttpServletRequest,HttpServletResponse,FilterChain)` класса `JwtRequestFilter`.

## Возвращает
`void`

## Поведение
- вызывает `JwtRequestFilter.extractJwtFromRequest`
- вызывает `JwtTokenUtil.validateAccessToken`
- вызывает `JwtTokenUtil.getEmailFromToken`
- вызывает `JwtRequestFilter.allowForRefreshToken`

## Зависимости
- `validateAccessToken` (method, calls) — сервис `config`
- `getEmailFromToken` (method, calls) — сервис `config`
- `allowForRefreshToken` (method, calls) — сервис `config`
- `extractJwtFromRequest` (method, calls) — сервис `config`
