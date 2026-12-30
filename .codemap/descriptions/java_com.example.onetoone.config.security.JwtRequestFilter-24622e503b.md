# JwtRequestFilter

## Назначение
`class` `com.example.onetoone.config.security.JwtRequestFilter` в сервисе `config`.

## Поля
- `NOT_TOKEN`: `String`
- `jwtTokenUtil`: `JwtTokenUtil`
- `userDetailsService`: `UserDetailsService`

## Методы
- `doFilterInternal(HttpServletRequest,HttpServletResponse,FilterChain)` → `void`
- `allowForRefreshToken(ExpiredJwtException,HttpServletRequest)` → `void`
- `extractJwtFromRequest(HttpServletRequest)` → `String`

## Зависимости
- `JwtTokenUtil` (class, references) — сервис `config`

