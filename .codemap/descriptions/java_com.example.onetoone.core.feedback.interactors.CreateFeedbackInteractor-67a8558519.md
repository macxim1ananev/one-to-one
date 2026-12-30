# CreateFeedback

## Назначение
Сценарий использования в сервисе `feedback`.

## Входы
- `oneToOneId`: `long`
- `authorId`: `long`
- `recipientId`: `long`
- `questions`: `List<UserAnswerRequest>`
- `message`: `String`

## Выходы
- `id`: `Long`
- `oneToOne`: `OneToOneResult`
- `author`: `UserResult`
- `recipient`: `UserResult`
- `userAnswerResults`: `List<UserAnswerRequestModel>`
- `message`: `String`

## Поведение
- вызывает `Feedbacks.getByOneToOneIdAndAuthorId`
- вызывает `Users.get`
- вызывает `OneToOnes.get`
- вызывает `FeedbackMapper.toEntity`
- вызывает `CreateFeedback.setFeedbackStatus`
- вызывает `CreateFeedback.getFeedback`
- вызывает `CreateFeedback.toUserAnswer`
- вызывает `CreateFeedback.saveUserAnswer`
- вызывает `KafkaGateway.sendUserAnswerEvent`
- вызывает `OneToOnes.put`
- вызывает `FeedbackMapper.toResult`

## Зависимости
- `Technologies` (interface, imports) — сервис `shared`
- `ServiceException` (class, imports) — сервис `shared`
- `FeedbackMapper` (interface, references) — сервис `feedback`
- `CreateFeedbackCommand` (class, references) — сервис `feedback`
- `UserAnswerRequest` (class, imports) — сервис `presentation`
- `ServiceException` (class, references) — сервис `shared`
- `UserAnswerEvent` (class, imports) — сервис `shared`
- `User` (entity, references) — сервис `user`
- `Technologies` (interface, references) — сервис `shared`
- `Feedbacks` (interface, imports) — сервис `shared`
- `UserAnswerEvent` (class, references) — сервис `shared`
- `OneToOne` (entity, imports) — сервис `one_to_one`
- `OneToOne` (entity, references) — сервис `one_to_one`
- `FeedbackResult` (class, imports) — сервис `feedback`
- `UserAnswerMapper` (interface, imports) — сервис `feedback`
- `User` (entity, imports) — сервис `user`
- `Users` (interface, references) — сервис `shared`
- `UserAnswer` (entity, references) — сервис `feedback`
- `UserAnswer` (entity, imports) — сервис `feedback`
- `OneToOnes` (interface, imports) — сервис `shared`
- `Feedbacks` (interface, references) — сервис `shared`
- `FeedbackResult` (class, references) — сервис `feedback`
- `Interactor` (interface, references) — сервис `shared`
- `Interactor` (interface, imports) — сервис `shared`
- `CreateFeedbackCommand` (class, imports) — сервис `feedback`
- `UserAnswerMapper` (interface, references) — сервис `feedback`
- `FeedbackMapper` (interface, imports) — сервис `feedback`
- `Feedback` (entity, references) — сервис `feedback`
- `Feedback` (entity, imports) — сервис `feedback`
- `Interactor` (interface, implements) — сервис `shared`
- `FeedbackStatus` (enum, imports) — сервис `one_to_one`
- `UserAnswers` (interface, imports) — сервис `shared`
- `UserAnswerRequest` (class, references) — сервис `presentation`
- `KafkaGateway` (interface, imports) — сервис `shared`
- `OneToOnes` (interface, references) — сервис `shared`
- `Users` (interface, imports) — сервис `shared`
- `UserAnswers` (interface, references) — сервис `shared`
- `KafkaGateway` (interface, references) — сервис `shared`
