# put

## Назначение
Метод `put(Technology)` класса `TechnologyAdapter`.

## Возвращает
`Technology`

## Поведение
- вызывает `TechnologyModelMapper.toModel`
- вызывает `TechnologyModelMapper.toEntity`

## Зависимости
- `toEntity` (method, calls) — сервис `inrastructure`
- `toModel` (method, calls) — сервис `inrastructure`
