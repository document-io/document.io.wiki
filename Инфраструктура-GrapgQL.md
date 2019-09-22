1. Кастомный `DocumentIODocumentExecuter`, чтобы не возникало проблем с конкурентностью в одноуровневых нодах графа
2. Кастомный `DocumentIOFieldBuilder`, чтобы не писать экстеншн методы с кучей обязательных дженерик параметров. Определяет возвращаемый тип, аргументы, валидацию, типизированный резолвер
3. Кастомный `DocumentIOGraphType` и `DocumentIOInputGraphType` для того, чтобы использовать `DocumentIOFieldBuilder`. Определяют филды, филд-листовый, не-налл филд
4. Кастомный `DocumentIOResolveFieldContext`. Из него можно вытащить фильтр, получить аргумент из поля input не указывая его
5. Кастомный `DocumentIOUserContext` для передачи HttpContext'a и сервисов
6. Абстракции `IDocumentIOResolver` и `IDocumentIOValidation`
7. Базовый фильтр и тип к нему