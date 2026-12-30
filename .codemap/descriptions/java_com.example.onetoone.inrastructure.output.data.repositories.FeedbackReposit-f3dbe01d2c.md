# FeedbackRepository

## Назначение
`interface` `com.example.onetoone.inrastructure.output.data.repositories.FeedbackRepository` в сервисе `inrastructure`.

## Методы
- `getByOneToOneIdAndRecipientId(Long,Long)` → `Optional<FeedbackModel>`
- `getByOneToOneIdAndAuthorId(long,long)` → `Optional<FeedbackModel>`

## Зависимости
- `FeedbackModel` (class, references) — сервис `inrastructure`
- `FeedbackModel` (class, imports) — сервис `inrastructure`

