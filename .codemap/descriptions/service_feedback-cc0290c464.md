# feedback

## Назначение
Сервис `feedback` — смысловая группа блоков, выделенная по структуре проекта.

## Состав
- Сценарии: `CreateFeedback`, `GetByOneToOneAndRecipientId`
- Классы/модули: `CreateFeedbackCommand`, `GetByOneToOneAndRecipientIdCommand`, `UserAnswerRequestModel`, `FeedbackResult`, `UserAnswerResult`, `Feedback`, `UserAnswer`, `FeedbackMapper`, `UserAnswerMapper`
- Методов: 11

## Связи
- сервис `shared`
- сервис `question`
- сервис `technology`
- сервис `presentation`
- сервис `user`
- сервис `one_to_one`
