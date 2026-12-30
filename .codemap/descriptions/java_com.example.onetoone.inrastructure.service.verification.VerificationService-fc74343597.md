# confirmationUserRegistration

## Назначение
Метод `confirmationUserRegistration(String)` класса `VerificationServiceImpl`.

## Возвращает
`String`

## Поведение
- вызывает `VerificationServiceImpl.getVerificationToken`
- вызывает `Users.get`
- вызывает `Users.put`

## Зависимости
- `put` (method, calls) — сервис `shared`
- `get` (method, calls) — сервис `shared`
- `getVerificationToken` (method, calls) — сервис `inrastructure`
