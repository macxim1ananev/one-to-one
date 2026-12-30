# saveUserAnswer

## Назначение
Метод `saveUserAnswer(List<UserAnswer>,Feedback)` класса `CreateFeedback`.

## Возвращает
`List<UserAnswer>`

## Поведение
- вызывает `UserAnswerMapper.toEntity`

## Зависимости
- `toEntity` (method, calls) — сервис `feedback`
