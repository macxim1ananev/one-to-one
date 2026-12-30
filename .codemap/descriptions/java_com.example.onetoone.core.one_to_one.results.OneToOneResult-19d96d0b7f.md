# OneToOneResult

## Назначение
`class` `com.example.onetoone.core.one_to_one.results.OneToOneResult` в сервисе `one_to_one`.

## Поля
- `id`: `long`
- `initiatorId`: `long`
- `opponentId`: `Long`
- `technology`: `TechnologyResult`
- `level`: `String`
- `dateTime`: `LocalDateTime`
- `status`: `String`
- `initiatorFeedback`: `String`
- `opponentFeedback`: `String`
- `comment`: `String`

## Зависимости
- `TechnologyResult` (class, references) — сервис `technology`
- `TechnologyResult` (class, imports) — сервис `technology`

