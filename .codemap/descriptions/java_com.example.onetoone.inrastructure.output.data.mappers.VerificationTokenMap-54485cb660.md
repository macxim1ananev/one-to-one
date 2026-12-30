# VerificationTokenMapper

## Назначение
`interface` `com.example.onetoone.inrastructure.output.data.mappers.VerificationTokenMapper` в сервисе `inrastructure`.

## Методы
- `toVerificationToken(Long,String)` → `VerificationToken`
- `toModel(VerificationToken)` → `VerificationTokenModel`
- `toEntity(VerificationTokenModel)` → `VerificationToken`

## Зависимости
- `VerificationTokenModel` (class, references) — сервис `inrastructure`
- `VerificationToken` (entity, imports) — сервис `user`
- `VerificationToken` (entity, references) — сервис `user`
- `VerificationTokenModel` (class, imports) — сервис `inrastructure`

