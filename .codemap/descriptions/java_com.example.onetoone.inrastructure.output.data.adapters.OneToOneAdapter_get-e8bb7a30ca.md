# getAllOpen

## Назначение
Метод `getAllOpen(Integer)` класса `OneToOneAdapter`.

## Возвращает
`EntityList<OneToOne>`

## Поведение
- вызывает `OneToOneRepository.findAllByStatusIdOrderByDateTimeAsc`

## Зависимости
- `findAllByStatusIdOrderByDateTimeAsc` (method, calls) — сервис `inrastructure`
