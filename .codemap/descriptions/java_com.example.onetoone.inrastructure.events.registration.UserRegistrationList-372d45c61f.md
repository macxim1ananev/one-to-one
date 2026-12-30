# confirmRegistration

## Назначение
Метод `confirmRegistration(OnRegistrationCompleteEvent)` класса `UserRegistrationListener`.

## Возвращает
`void`

## Поведение
- вызывает `VerificationService.createVerificationToken`
- вызывает `MailSenderService.send`

## Зависимости
- `send` (method, calls) — сервис `inrastructure`
- `createVerificationToken` (method, calls) — сервис `inrastructure`
