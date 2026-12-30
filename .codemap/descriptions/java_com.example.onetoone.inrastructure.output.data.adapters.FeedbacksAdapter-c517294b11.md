# FeedbacksAdapter

## Назначение
`class` `com.example.onetoone.inrastructure.output.data.adapters.FeedbacksAdapter` в сервисе `inrastructure`.

## Поля
- `mapper`: `FeedbackModelMapper`
- `repository`: `FeedbackRepository`

## Методы
- `put(Feedback)` → `Feedback`
- `get(Long)` → `Optional<Feedback>`
- `getByOneToOneIdAndRecipientId(Long,Long)` → `Optional<Feedback>`
- `getByOneToOneIdAndAuthorId(long,long)` → `Optional<Feedback>`

## Зависимости
- `Feedbacks` (interface, imports) — сервис `shared`
- `FeedbackModelMapper` (interface, imports) — сервис `inrastructure`
- `Feedbacks` (interface, references) — сервис `shared`
- `Feedbacks` (interface, implements) — сервис `shared`
- `Feedback` (entity, imports) — сервис `feedback`
- `FeedbackRepository` (interface, imports) — сервис `inrastructure`
- `Feedback` (entity, references) — сервис `feedback`
- `FeedbackRepository` (interface, references) — сервис `inrastructure`
- `FeedbackModelMapper` (interface, references) — сервис `inrastructure`

