# Questions

## Назначение
`interface` `com.example.onetoone.core.service.interfaces.Questions` в сервисе `shared`.

## Методы
- `put(Question)` → `Question`
- `getAllByUserId(long)` → `List<Question>`
- `getAll(ListFilter)` → `EntityList<Question>`
- `getById(long)` → `Optional<Question>`

## Зависимости
- `ListFilter` (class, imports) — сервис `shared`
- `EntityList` (class, imports) — сервис `shared`
- `Question` (entity, references) — сервис `question`
- `EntityList` (class, references) — сервис `shared`
- `ListFilter` (class, references) — сервис `shared`
- `Question` (entity, imports) — сервис `question`

