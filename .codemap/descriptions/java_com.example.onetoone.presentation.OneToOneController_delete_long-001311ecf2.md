# delete

## Назначение
Метод `delete(long)` класса `OneToOneController`.

## Возвращает
`ResponseEntity<?>`

## Поведение
- вызывает `CommandBus.execute`

## Зависимости
- `execute` (method, calls) — сервис `shared`
