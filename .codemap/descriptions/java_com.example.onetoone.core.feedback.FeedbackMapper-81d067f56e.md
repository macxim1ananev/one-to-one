# FeedbackMapper

## Назначение
`interface` `com.example.onetoone.core.feedback.FeedbackMapper` в сервисе `feedback`.

## Методы
- `toEntity(CreateFeedbackCommand,User,User,OneToOne)` → `Feedback`
- `toResult(Feedback,List<UserAnswer>)` → `FeedbackResult`

## Зависимости
- `CreateFeedbackCommand` (class, imports) — сервис `feedback`
- `FeedbackResult` (class, imports) — сервис `feedback`
- `UserAnswerMapper` (interface, references) — сервис `feedback`
- `TechnologyMapper` (interface, references) — сервис `technology`
- `UserAnswer` (entity, imports) — сервис `feedback`
- `Technology` (entity, references) — сервис `technology`
- `OneToOne` (entity, references) — сервис `one_to_one`
- `Feedback` (entity, imports) — сервис `feedback`
- `TechnologyMapper` (interface, imports) — сервис `technology`
- `FeedbackResult` (class, references) — сервис `feedback`
- `User` (entity, references) — сервис `user`
- `OneToOne` (entity, imports) — сервис `one_to_one`
- `Feedback` (entity, references) — сервис `feedback`
- `Technology` (entity, imports) — сервис `technology`
- `User` (entity, imports) — сервис `user`
- `UserAnswer` (entity, references) — сервис `feedback`
- `CreateFeedbackCommand` (class, references) — сервис `feedback`

