# filterChain

## Назначение
Метод `filterChain(HttpSecurity)` класса `WebSecurityConfig`.

## Возвращает
`SecurityFilterChain`

## Поведение
- вызывает `WebSecurityConfig.authenticationProvider`
- вызывает `WebSecurityConfig.authenticationJwtTokenFilter`

## Зависимости
- `authenticationProvider` (method, calls) — сервис `config`
- `authenticationJwtTokenFilter` (method, calls) — сервис `config`
