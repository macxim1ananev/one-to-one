# KafkaProducerConfig

## Назначение
`class` `com.example.onetoone.config.KafkaProducerConfig` в сервисе `config`.

## Поля
- `kafkaServer`: `String`
- `kafkaProducerId`: `String`
- `userAnswerTopic`: `String`

## Методы
- `producerConfigs()` → `Map<String,Object>`
- `producerFactory()` → `ProducerFactory<String,UserAnswerEvent>`
- `kafkaTemplate()` → `KafkaTemplate<String,UserAnswerEvent>`
- `admin()` → `KafkaAdmin`
- `declare()` → `KafkaAdmin.NewTopics`

## Зависимости
- `UserAnswerEvent` (class, imports) — сервис `shared`
- `UserAnswerEvent` (class, references) — сервис `shared`

