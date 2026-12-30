# authenticationProvider

## Назначение
Метод `authenticationProvider()` класса `WebSecurityConfig`.

## Возвращает
`DaoAuthenticationProvider`

## Поведение
- вызывает `WebSecurityConfig.passwordEncoder`

## Зависимости
- `passwordEncoder` (method, calls) — сервис `config`
