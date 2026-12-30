# Feedbacks

## Назначение
`interface` `com.example.onetoone.core.service.interfaces.Feedbacks` в сервисе `shared`.

## Методы
- `put(Feedback)` → `Feedback`
- `get(Long)` → `Optional<Feedback>`
- `getByOneToOneIdAndRecipientId(Long,Long)` → `Optional<Feedback>`
- `getByOneToOneIdAndAuthorId(long,long)` → `Optional<Feedback>`

## Зависимости
- `Feedback` (entity, references) — сервис `feedback`
- `Feedback` (entity, imports) — сервис `feedback`

