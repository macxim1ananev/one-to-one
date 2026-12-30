# get

## Назначение
Метод `get(Long)` класса `TechnologyAdapter`.

## Возвращает
`Optional<Technology>`

## Поведение
- вызывает `TechnologyRepository.findById`

## Зависимости
- `findById` (method, calls) — сервис `inrastructure`
