# getAll

## Назначение
Метод `getAll(int,int,String,String)` класса `OneToOneController`.

## Возвращает
`ListView<OneToOneView>`

## Поведение
- вызывает `CommandBus.execute`

## Зависимости
- `execute` (method, calls) — сервис `shared`
