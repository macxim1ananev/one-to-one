# execute

## Назначение
Метод `execute(CreateFeedbackCommand)` класса `CreateFeedback`.

## Возвращает
`FeedbackResult`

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
- `toEntity` (method, calls) — сервис `feedback`
- `saveUserAnswer` (method, calls) — сервис `feedback`
- `put` (method, calls) — сервис `shared`
- `get` (method, calls) — сервис `shared`
- `setFeedbackStatus` (method, calls) — сервис `feedback`
- `getByOneToOneIdAndAuthorId` (method, calls) — сервис `shared`
- `toResult` (method, calls) — сервис `feedback`
- `getFeedback` (method, calls) — сервис `feedback`
- `sendUserAnswerEvent` (method, calls) — сервис `shared`
- `toUserAnswer` (method, calls) — сервис `feedback`
