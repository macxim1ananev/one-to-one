# VerificationTokens

## Назначение
`interface` `com.example.onetoone.core.service.interfaces.VerificationTokens` в сервисе `shared`.

## Методы
- `save(VerificationToken)` → `VerificationToken`
- `getUserVerificationToken(String)` → `Optional<VerificationToken>`

## Зависимости
- `VerificationToken` (entity, imports) — сервис `user`
- `VerificationToken` (entity, references) — сервис `user`

