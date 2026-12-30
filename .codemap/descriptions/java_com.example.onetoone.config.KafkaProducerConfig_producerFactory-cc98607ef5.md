# producerFactory

## Назначение
Метод `producerFactory()` класса `KafkaProducerConfig`.

## Возвращает
`ProducerFactory<String,UserAnswerEvent>`

## Поведение
- вызывает `KafkaProducerConfig.producerConfigs`

## Зависимости
- `producerConfigs` (method, calls) — сервис `config`
