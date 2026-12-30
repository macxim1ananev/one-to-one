# UserRegistrationListener

## Назначение
`class` `com.example.onetoone.inrastructure.events.registration.UserRegistrationListener` в сервисе `inrastructure`.

## Поля
- `mailSenderService`: `MailSenderService`
- `verificationService`: `VerificationService`
- `ip`: `String`
- `port`: `String`

## Методы
- `onApplicationEvent(OnRegistrationCompleteEvent)` → `void`
- `confirmRegistration(OnRegistrationCompleteEvent)` → `void`

## Зависимости
- `VerificationService` (interface, references) — сервис `inrastructure`
- `Message` (class, imports) — сервис `inrastructure`
- `MailSenderService` (interface, imports) — сервис `inrastructure`
- `MailSenderService` (interface, references) — сервис `inrastructure`
- `VerificationService` (interface, imports) — сервис `inrastructure`
- `OnRegistrationCompleteEvent` (class, references) — сервис `inrastructure`

