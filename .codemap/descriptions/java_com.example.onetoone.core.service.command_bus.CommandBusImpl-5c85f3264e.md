# CommandBusImpl

## Назначение
`class` `com.example.onetoone.core.service.command_bus.CommandBusImpl` в сервисе `shared`.

## Поля
- `interactors`: `Map<Class<?>,Interactor>`

## Методы
- `<init>(List<Interactor>)`
- `execute(C)` → `R`
- `getInteractorCommandClass(Interactor)` → `Class<?>`

## Зависимости
- `CommandBus` (interface, implements) — сервис `shared`
- `CommandBus` (interface, references) — сервис `shared`
- `Interactor` (interface, references) — сервис `shared`
- `Interactor` (interface, imports) — сервис `shared`
- `Command` (interface, references) — сервис `shared`

