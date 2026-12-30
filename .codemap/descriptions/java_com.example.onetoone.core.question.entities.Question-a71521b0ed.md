# Question

## Назначение
`class` `com.example.onetoone.core.question.entities.Question` в сервисе `question`.

## Поля
- `id`: `Long`
- `question`: `String`
- `answer`: `String`
- `technology`: `Technology`
- `userId`: `Long`

## Зависимости
- `Technology` (entity, imports) — сервис `technology`
- `Technology` (entity, references) — сервис `technology`

