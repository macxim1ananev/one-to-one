# OneToOneController

## Назначение
`class` `com.example.onetoone.presentation.OneToOneController` в сервисе `presentation`.

## Поля
- `commandBus`: `CommandBus`
- `mapper`: `OneToOneViewMapper`

## Методы
- `create(CreateOneToOneRequest)` → `OneToOneView`
- `get(Long)` → `OneToOneView`
- `update(UpdateOneToOneRequest)` → `OneToOneView`
- `accept(AcceptOneToOneRequest)` → `OneToOneView`
- `close(long,CloseOneToOneRequest)` → `OneToOneView`
- `delete(long)` → `ResponseEntity<?>`
- `getAll(int,int,String,String)` → `ListView<OneToOneView>`
- `getAllUserOneToOne(Long)` → `ListView<OneToOneView>`

## Зависимости
- `CloseOneToOneRequest` (class, references) — сервис `presentation`
- `ResultModelList` (class, imports) — сервис `shared`
- `AcceptOneToOneRequest` (class, imports) — сервис `presentation`
- `OneToOneViewMapper` (interface, references) — сервис `presentation`
- `ListView` (class, references) — сервис `presentation`
- `CreateOneToOneRequest` (class, references) — сервис `presentation`
- `CreateOneToOneRequest` (class, imports) — сервис `presentation`
- `ListView` (class, imports) — сервис `presentation`
- `OneToOneViewMapper` (interface, imports) — сервис `presentation`
- `CommandBus` (interface, imports) — сервис `shared`
- `CloseOneToOneRequest` (class, imports) — сервис `presentation`
- `AcceptOneToOneRequest` (class, references) — сервис `presentation`
- `OneToOneResult` (class, imports) — сервис `one_to_one`
- `UpdateOneToOneRequest` (class, imports) — сервис `presentation`
- `OneToOneResult` (class, references) — сервис `one_to_one`
- `ResultModelList` (class, references) — сервис `shared`
- `OneToOneView` (class, references) — сервис `presentation`
- `OneToOneView` (class, imports) — сервис `presentation`
- `CommandBus` (interface, references) — сервис `shared`
- `UpdateOneToOneRequest` (class, references) — сервис `presentation`
- `Permissions` (enum, imports) — сервис `user`

