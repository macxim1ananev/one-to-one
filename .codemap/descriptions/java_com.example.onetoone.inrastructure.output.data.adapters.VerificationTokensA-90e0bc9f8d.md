# save

## Назначение
Метод `save(VerificationToken)` класса `VerificationTokensAdapter`.

## Возвращает
`VerificationToken`

## Поведение
- вызывает `VerificationTokenMapper.toModel`
- вызывает `VerificationTokenMapper.toEntity`

## Зависимости
- `toModel` (method, calls) — сервис `inrastructure`
- `toEntity` (method, calls) — сервис `inrastructure`
