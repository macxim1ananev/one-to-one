# QuestionController

## Назначение
`class` `com.example.onetoone.presentation.QuestionController` в сервисе `presentation`.

## Поля
- `mapper`: `QuestionViewMapper`
- `commandBus`: `CommandBus`

## Методы
- `addListQuestions(Long,CreateQuestionRequest)` → `QuestionListView`
- `get(Long)` → `QuestionView`
- `update(Long,QuestionRequest)` → `QuestionView`
- `getAll(Long,int,int,String,String)` → `ListView<QuestionView>`
- `addUserIdCriteria(long,Set<SearchCriteria>)` → `void`

## Зависимости
- `CreateQuestionRequest` (class, imports) — сервис `presentation`
- `QuestionListView` (class, references) — сервис `presentation`
- `ListView` (class, references) — сервис `presentation`
- `ResultModelList` (class, references) — сервис `shared`
- `QuestionResult` (class, references) — сервис `question`
- `QuestionRequest` (class, references) — сервис `question`
- `CommandBus` (interface, references) — сервис `shared`
- `QuestionView` (class, references) — сервис `presentation`
- `QuestionListView` (class, imports) — сервис `presentation`
- `QuestionResult` (class, imports) — сервис `question`
- `QuestionView` (class, imports) — сервис `presentation`
- `CreateQuestionRequest` (class, references) — сервис `presentation`
- `QuestionViewMapper` (interface, imports) — сервис `presentation`
- `QuestionViewMapper` (interface, references) — сервис `presentation`
- `ListView` (class, imports) — сервис `presentation`
- `SearchCriteria` (class, references) — сервис `shared`
- `SearchCriteria` (class, imports) — сервис `shared`
- `Permissions` (enum, imports) — сервис `user`
- `ResultModelList` (class, imports) — сервис `shared`
- `CommandBus` (interface, imports) — сервис `shared`

