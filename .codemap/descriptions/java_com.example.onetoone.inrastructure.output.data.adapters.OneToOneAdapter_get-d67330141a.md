# getAllUserOneToOne

## Назначение
Метод `getAllUserOneToOne(Long)` класса `OneToOneAdapter`.

## Возвращает
`EntityList<OneToOne>`

## Поведение
- вызывает `OneToOneRepository.findAllByInitiatorIdOrOpponentId`

## Зависимости
- `findAllByInitiatorIdOrOpponentId` (method, calls) — сервис `inrastructure`
