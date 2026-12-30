# getAllUserOpenOneToOne

## Назначение
Метод `getAllUserOpenOneToOne(Long)` класса `OneToOneAdapter`.

## Возвращает
`EntityList<OneToOne>`

## Поведение
- вызывает `OneToOneRepository.findAllByInitiatorIdAndStatusId`

## Зависимости
- `findAllByInitiatorIdAndStatusId` (method, calls) — сервис `inrastructure`
