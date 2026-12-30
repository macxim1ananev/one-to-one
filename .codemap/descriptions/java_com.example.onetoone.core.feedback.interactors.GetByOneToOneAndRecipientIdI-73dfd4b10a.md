# execute

## Назначение
Метод `execute(GetByOneToOneAndRecipientIdCommand)` класса `GetByOneToOneAndRecipientId`.

## Возвращает
`FeedbackResult`

## Поведение
- вызывает `Feedbacks.getByOneToOneIdAndRecipientId`
- вызывает `UserAnswers.getAllByFeedbackId`
- вызывает `FeedbackMapper.toResult`

## Зависимости
- `getAllByFeedbackId` (method, calls) — сервис `shared`
- `getByOneToOneIdAndRecipientId` (method, calls) — сервис `shared`
- `toResult` (method, calls) — сервис `feedback`
