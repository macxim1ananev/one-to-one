# FeedbackModel

## Назначение
`class` `com.example.onetoone.inrastructure.output.data.models.FeedbackModel` в сервисе `inrastructure`.

## Поля
- `id`: `Long`
- `oneToOne`: `OneToOneModel`
- `author`: `UserModel`
- `recipient`: `UserModel`
- `message`: `String`

## Зависимости
- `UserModel` (class, references) — сервис `inrastructure`
- `OneToOneModel` (class, references) — сервис `inrastructure`

