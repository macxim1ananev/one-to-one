# createVerificationToken

## Назначение
Метод `createVerificationToken(Long,String)` класса `VerificationServiceImpl`.

## Возвращает
`void`

## Поведение
- вызывает `VerificationTokenMapper.toVerificationToken`
- вызывает `VerificationTokens.save`

## Зависимости
- `save` (method, calls) — сервис `shared`
- `toVerificationToken` (method, calls) — сервис `inrastructure`
