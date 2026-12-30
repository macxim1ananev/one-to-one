# VerificationTokensAdapter

## Назначение
`class` `com.example.onetoone.inrastructure.output.data.adapters.VerificationTokensAdapter` в сервисе `inrastructure`.

## Поля
- `repository`: `VerificationTokenRepository`
- `mapper`: `VerificationTokenMapper`

## Методы
- `save(VerificationToken)` → `VerificationToken`
- `getUserVerificationToken(String)` → `Optional<VerificationToken>`

## Зависимости
- `VerificationToken` (entity, references) — сервис `user`
- `VerificationTokens` (interface, implements) — сервис `shared`
- `VerificationTokens` (interface, references) — сервис `shared`
- `VerificationTokenMapper` (interface, imports) — сервис `inrastructure`
- `VerificationTokenMapper` (interface, references) — сервис `inrastructure`
- `VerificationTokens` (interface, imports) — сервис `shared`
- `VerificationTokenRepository` (interface, references) — сервис `inrastructure`
- `VerificationToken` (entity, imports) — сервис `user`
- `VerificationTokenRepository` (interface, imports) — сервис `inrastructure`

