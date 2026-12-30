# GetByOneToOneAndRecipientId

## Назначение
Сценарий использования в сервисе `feedback`.

## Входы
- `oneToOneId`: `Long`
- `recipientId`: `Long`

## Выходы
- `id`: `Long`
- `oneToOne`: `OneToOneResult`
- `author`: `UserResult`
- `recipient`: `UserResult`
- `userAnswerResults`: `List<UserAnswerRequestModel>`
- `message`: `String`

## Поведение
- вызывает `Feedbacks.getByOneToOneIdAndRecipientId`
- вызывает `UserAnswers.getAllByFeedbackId`
- вызывает `FeedbackMapper.toResult`

## Зависимости
- `Interactor` (interface, imports) — сервис `shared`
- `FeedbackMapper` (interface, imports) — сервис `feedback`
- `Feedbacks` (interface, references) — сервис `shared`
- `UserAnswers` (interface, references) — сервис `shared`
- `ServiceException` (class, references) — сервис `shared`
- `UserAnswers` (interface, imports) — сервис `shared`
- `FeedbackResult` (class, references) — сервис `feedback`
- `FeedbackMapper` (interface, references) — сервис `feedback`
- `FeedbackResult` (class, imports) — сервис `feedback`
- `UserAnswer` (entity, references) — сервис `feedback`
- `Interactor` (interface, implements) — сервис `shared`
- `GetByOneToOneAndRecipientIdCommand` (class, references) — сервис `feedback`
- `Interactor` (interface, references) — сервис `shared`
- `UserAnswer` (entity, imports) — сервис `feedback`
- `Feedbacks` (interface, imports) — сервис `shared`
- `ServiceException` (class, imports) — сервис `shared`
- `GetByOneToOneAndRecipientIdCommand` (class, imports) — сервис `feedback`
