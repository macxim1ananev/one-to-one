# loadUserByEmail

## Назначение
Метод `loadUserByEmail(String)` класса `UserAdapter`.

## Возвращает
`Optional<User>`

## Поведение
- вызывает `UserRepository.findByEmail`

## Зависимости
- `findByEmail` (method, calls) — сервис `inrastructure`
