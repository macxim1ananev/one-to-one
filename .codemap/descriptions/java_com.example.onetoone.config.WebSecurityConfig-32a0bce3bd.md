# WebSecurityConfig

## Назначение
`class` `com.example.onetoone.config.WebSecurityConfig` в сервисе `config`.

## Поля
- `userDetailsService`: `UserDetailServiceImpl`
- `unauthorizedHandler`: `JwtAuthenticationEntryPointConfiguration`
- `jwtTokenUtil`: `JwtTokenUtil`
- `corsAllowedOrigins`: `String[]`

## Методы
- `authenticationJwtTokenFilter()` → `JwtRequestFilter`
- `authenticationProvider()` → `DaoAuthenticationProvider`
- `authenticationManager(AuthenticationConfiguration)` → `AuthenticationManager`
- `passwordEncoder()` → `PasswordEncoder`
- `filterChain(HttpSecurity)` → `SecurityFilterChain`
- `webSecurityCustomizer()` → `WebSecurityCustomizer`
- `corsConfigurationSource()` → `CorsConfigurationSource`

## Зависимости
- `JwtAuthenticationEntryPointConfiguration` (class, references) — сервис `config`
- `UserDetailServiceImpl` (class, references) — сервис `config`
- `JwtTokenUtil` (class, imports) — сервис `config`
- `UserDetailServiceImpl` (class, imports) — сервис `config`
- `JwtRequestFilter` (class, imports) — сервис `config`
- `JwtTokenUtil` (class, references) — сервис `config`
- `JwtRequestFilter` (class, references) — сервис `config`

