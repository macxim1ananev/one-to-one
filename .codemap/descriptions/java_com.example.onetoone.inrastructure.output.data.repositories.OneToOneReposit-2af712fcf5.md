# OneToOneRepository

## Назначение
`interface` `com.example.onetoone.inrastructure.output.data.repositories.OneToOneRepository` в сервисе `inrastructure`.

## Методы
- `findAll(Specification<OneToOneModel>,Pageable)` → `Page<OneToOneModel>`
- `countByOpponentId(Long)` → `Integer`
- `findAllByInitiatorIdOrOpponentId(Long,Long)` → `List<OneToOneModel>`
- `findAllByStatusIdOrderByDateTimeAsc(Integer)` → `List<OneToOneModel>`
- `findAllByInitiatorIdAndStatusId(Long,Integer)` → `List<OneToOneModel>`

## Зависимости
- `OneToOneModel` (class, imports) — сервис `inrastructure`
- `OneToOneModel` (class, references) — сервис `inrastructure`

