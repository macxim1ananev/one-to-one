# TechnologyRepository

## Назначение
`interface` `com.example.onetoone.inrastructure.output.data.repositories.TechnologyRepository` в сервисе `inrastructure`.

## Методы
- `findById(Long)` → `Optional<TechnologyModel>`
- `findAll(Specification<TechnologyModel>,Pageable)` → `Page<TechnologyModel>`

## Зависимости
- `TechnologyModel` (class, references) — сервис `inrastructure`
- `TechnologyModel` (class, imports) — сервис `inrastructure`

