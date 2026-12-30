# KafkaGatewayImpl

## Назначение
`class` `com.example.onetoone.inrastructure.output.producers.kafka.KafkaGatewayImpl` в сервисе `inrastructure`.

## Поля
- `kafkaTemplate`: `KafkaTemplate<String,UserAnswerEvent>`
- `userAnswerTopic`: `String`
- `userAnswerTopicKey`: `String`

## Методы
- `sendUserAnswerEvent(UserAnswerEvent)` → `void`

## Зависимости
- `BaseEvent` (class, imports) — сервис `shared`
- `UserAnswerEvent` (class, references) — сервис `shared`
- `KafkaGateway` (interface, imports) — сервис `shared`
- `KafkaGateway` (interface, references) — сервис `shared`
- `UserAnswerEvent` (class, imports) — сервис `shared`
- `KafkaGateway` (interface, implements) — сервис `shared`

