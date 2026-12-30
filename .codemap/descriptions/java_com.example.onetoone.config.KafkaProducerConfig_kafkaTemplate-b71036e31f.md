# kafkaTemplate

## Назначение
Метод `kafkaTemplate()` класса `KafkaProducerConfig`.

## Возвращает
`KafkaTemplate<String,UserAnswerEvent>`

## Поведение
- вызывает `KafkaProducerConfig.producerFactory`

## Зависимости
- `producerFactory` (method, calls) — сервис `config`
