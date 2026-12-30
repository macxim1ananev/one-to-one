# VerificationServiceImpl

## Назначение
`class` `com.example.onetoone.inrastructure.service.verification.VerificationServiceImpl` в сервисе `inrastructure`.

## Поля
- `verificationTokens`: `VerificationTokens`
- `users`: `Users`
- `verificationTokenMapper`: `VerificationTokenMapper`

## Методы
- `createVerificationToken(Long,String)` → `void`
- `confirmationUserRegistration(String)` → `String`
- `getVerificationToken(String)` → `VerificationToken`

## Зависимости
- `VerificationToken` (entity, imports) — сервис `user`
- `Message` (class, imports) — сервис `inrastructure`
- `VerificationService` (interface, implements) — сервис `inrastructure`
- `VerificationToken` (entity, references) — сервис `user`
- `ServiceException` (class, references) — сервис `shared`
- `UserStatus` (enum, imports) — сервис `user`
- `VerificationTokens` (interface, imports) — сервис `shared`
- `VerificationTokens` (interface, references) — сервис `shared`
- `VerificationService` (interface, references) — сервис `inrastructure`
- `ServiceException` (class, imports) — сервис `shared`
- `Users` (interface, imports) — сервис `shared`
- `VerificationTokenMapper` (interface, imports) — сервис `inrastructure`
- `VerificationTokenMapper` (interface, references) — сервис `inrastructure`
- `Users` (interface, references) — сервис `shared`

