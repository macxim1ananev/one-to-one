# OneToOneModel

## Назначение
`class` `com.example.onetoone.inrastructure.output.data.models.OneToOneModel` в сервисе `inrastructure`.

## Поля
- `id`: `Long`
- `initiator`: `UserModel`
- `opponent`: `UserModel`
- `technology`: `TechnologyModel`
- `dateTime`: `LocalDateTime`
- `levelId`: `Integer`
- `statusId`: `Integer`
- `initiatorFeedbackStatusId`: `Integer`
- `opponentFeedbackStatusId`: `Integer`
- `comment`: `String`

## Зависимости
- `TechnologyModel` (class, references) — сервис `inrastructure`
- `UserModel` (class, references) — сервис `inrastructure`

