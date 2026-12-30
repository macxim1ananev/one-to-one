# OneToOneView

## Назначение
`class` `com.example.onetoone.presentation.view.OneToOneView` в сервисе `presentation`.

## Поля
- `id`: `long`
- `initiatorId`: `long`
- `opponentId`: `Long`
- `technology`: `TechnologyView`
- `dateTime`: `LocalDateTime`
- `initiatorFeedback`: `String`
- `opponentFeedback`: `String`
- `level`: `String`
- `status`: `String`
- `comment`: `String`

## Зависимости
- `TechnologyView` (class, references) — сервис `presentation`

