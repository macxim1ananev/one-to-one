# OneToOneMapper

## Назначение
`interface` `com.example.onetoone.core.one_to_one.OneToOneMapper` в сервисе `one_to_one`.

## Методы
- `toEntity(CreateOneToOneCommand,User,Technology)` → `OneToOne`
- `toResult(OneToOne)` → `OneToOneResult`
- `updateEntity(OneToOne,UpdateOneToOneCommand,Technology)` → `void`

## Зависимости
- `OneToOneResult` (class, references) — сервис `one_to_one`
- `CreateOneToOneCommand` (class, imports) — сервис `one_to_one`
- `FeedbackStatus` (enum, imports) — сервис `one_to_one`
- `UpdateOneToOneCommand` (class, imports) — сервис `one_to_one`
- `Technology` (entity, references) — сервис `technology`
- `FeedbackStatus` (enum, references) — сервис `one_to_one`
- `User` (entity, references) — сервис `user`
- `UpdateOneToOneCommand` (class, references) — сервис `one_to_one`
- `Technology` (entity, imports) — сервис `technology`
- `OneToOne` (entity, imports) — сервис `one_to_one`
- `CreateOneToOneCommand` (class, references) — сервис `one_to_one`
- `User` (entity, imports) — сервис `user`
- `OneToOneLevel` (enum, references) — сервис `one_to_one`
- `OneToOneStatus` (enum, imports) — сервис `one_to_one`
- `OneToOneResult` (class, imports) — сервис `one_to_one`
- `OneToOne` (entity, references) — сервис `one_to_one`
- `OneToOneStatus` (enum, references) — сервис `one_to_one`
- `OneToOneLevel` (enum, imports) — сервис `one_to_one`

