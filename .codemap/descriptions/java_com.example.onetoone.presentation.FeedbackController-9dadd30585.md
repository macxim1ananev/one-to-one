# FeedbackController

## Назначение
`class` `com.example.onetoone.presentation.FeedbackController` в сервисе `presentation`.

## Поля
- `mapper`: `FeedbackViewMapper`
- `commandBus`: `CommandBus`

## Методы
- `create(CreateFeedbackRequest)` → `FeedbackView`
- `getByOneToOneAndRecipientId(Long,Long)` → `FeedbackView`

## Зависимости
- `CreateFeedbackCommand` (class, imports) — сервис `feedback`
- `CreateFeedbackRequest` (class, references) — сервис `presentation`
- `FeedbackViewMapper` (interface, imports) — сервис `presentation`
- `CommandBus` (interface, imports) — сервис `shared`
- `FeedbackView` (class, references) — сервис `presentation`
- `Permissions` (enum, imports) — сервис `user`
- `CommandBus` (interface, references) — сервис `shared`
- `CreateFeedbackRequest` (class, imports) — сервис `presentation`
- `FeedbackView` (class, imports) — сервис `presentation`
- `GetByOneToOneAndRecipientIdCommand` (class, imports) — сервис `feedback`
- `FeedbackViewMapper` (interface, references) — сервис `presentation`

