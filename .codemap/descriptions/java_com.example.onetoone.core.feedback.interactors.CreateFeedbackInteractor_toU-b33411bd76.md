# toUserAnswer

## Назначение
Метод `toUserAnswer(List<UserAnswerRequest>)` класса `CreateFeedback`.

## Возвращает
`List<UserAnswer>`

## Поведение
- вызывает `Technologies.get`
- вызывает `UserAnswerMapper.toUserAnswer`

## Зависимости
- `get` (method, calls) — сервис `shared`
- `toUserAnswer` (method, calls) — сервис `feedback`
