# Search Frontend Tech Debt

## Цель

Этот документ фиксирует текущее состояние фронтового техдолга вокруг поиска туров после перехода на потоковую выдачу через websocket и после последних этапов декомпозиции `search factory`.

Документ должен отвечать на два вопроса:
- что уже вынесено и больше не является основной проблемой
- что еще осталось сделать, чтобы search flow стал дешевле в поддержке

## Что уже сделано

### Базовый websocket flow уже стабилизирован

Сделано:
- добавлена потоковая выдача через `TOUR_SEARCH_RESULTS`
- progress переведен на `TOUR_SEARCH_STATUS`
- убрана race condition с дублирующими websocket-подписками
- добавлено закрытие старой websocket-сессии при смене `query_id`
- websocket search переведен на lazy singleton client с переиспользованием соединения между поисками
- добавлен idle disconnect после `30s` без активной search-подписки
- финальный `POST tours/search/{id}` оставлен authoritative источником истины

Это означает, что текущий продуктовый сценарий поиска уже работает корректно и не требует backend-изменений для базового продолжения рефактора.

### Из большой search factory уже вынесены отдельные части

Уже выделены:
- `search-results` helpers
  - pure merge logic для initial result, streamed partial results и final actualize
- `search-progress` helpers
  - backend-truth progress math без UI smoothing
- `search ws session`
  - lifecycle websocket-сессии вынесен из общего search flow
- `search-recovery-flow`
  - continuation/reload orchestration вынесен из основной фабрики
- `search-core`
  - results/loading/error/progress state вынесены в отдельный модуль
- `search-form`
  - form config и default values вынесены из фабрики
- `search-form-state`
  - derived stores формы вынесены из фабрики
- `search-submit`
  - submit/update/reset wiring вынесен из фабрики

Итог:
- `shared/lib/factories/search.ts` больше не содержит всю логику в одном месте
- фабрика теперь ближе к composition root, чем к монолитному модулю

### Loader-side логика тоже упрощена

Сделано:
- backend progress и display progress разделены сильнее
- loader больше не выбирает активный search instance через неявный `max`
- введена явная модель active search instance
- loader слушает семантические сигналы `searchActivated` / `searchCompleted`, а не raw внутренние query events

### Тестовое покрытие стало лучше

Добавлены и/или укреплены:
- unit tests на merge policy
- unit tests на progress math
- unit tests на websocket session lifecycle
- unit tests на recovery decisions
- integration tests на search flow
- tests на active search loader model

Это уже заметно снижает стоимость следующих рефакторов.

## Что уже закрыто по этапам

### Этап 1. Выделить pure logic

Статус: `закрыто`

Сделано:
- merge results вынесен в pure helpers
- progress math вынесен в pure helpers
- добавлены отдельные unit tests

### Этап 2. Выделить websocket session layer

Статус: `закрыто`

Сделано:
- websocket lifecycle вынесен в отдельный слой
- dedup/cancel/completion больше не размазаны по общей фабрике
- полные reconnect на каждый новый `query_id` больше не обязательны
- добавлены отдельные tests на session lifecycle

### Этап 3. Явно разделить backend progress и display progress

Статус: `в основном закрыто`

Сделано:
- backend progress хранится отдельно как domain truth
- display smoothing остался только в loader
- loader использует явный active search instance

Что осталось:
- при желании можно еще сильнее закрепить naming и public contracts, чтобы presentation layer не тянул лишние низкоуровневые store’ы

### Этап 4. Упростить search factory

Статус: `в основном закрыто`

Сделано:
- вынесены form config, form-derived state, core state, recovery flow, submit flow
- публичный API фабрики сужен
- из public return убраны неиспользуемые runtime-поля
- `return` сгруппирован по смысловым блокам

Что осталось:
- сама фабрика все еще является общей низкоуровневой точкой доступа для многих feature/entity consumers
- вокруг нее еще нет более явных slice-level public APIs

### Этап 5. Укрепить тесты

Статус: `частично закрыто`

Сделано:
- закрыты основные unit-level пробелы
- integration tests больше не завязаны на скрытые внутренности public API
- добавлены сценарии на singleton websocket lifecycle и idle disconnect

Что осталось:
- можно добавить еще несколько сценариев на сложные последовательности смены `query_id`
- можно усилить cross-slice tests на реальных consumers, если начнется следующий слой декомпозиции

### Этап 6. Ослабить блокировку нового поиска

Статус: `в основном закрыто`

Сделано:
- добавлен отдельный `$isInitSearchLoading` для initial request
- search button больше не обязана блокироваться на весь websocket/actualize цикл
- новый поиск можно запускать повторно, не дожидаясь полного завершения предыдущего stream

Что осталось:
- можно усилить consumer-level проверки на UX сценарии "быстрый повторный поиск поверх незавершенного предыдущего"

## Что остается проблемой сейчас

### 1. Слишком много прямых consumers у общей search factory

Сейчас `$$mainSearch`, `$$hotelSearch`, `$$constructorSearch` используются напрямую в:
- `features/*`
- `entities/*`
- `widgets/*`
- `pagesLayer/*`
- части `shared/*`

Проблема не в том, что фабрика снова раздута внутренне. Проблема теперь в другом:
- слишком много модулей знают про низкоуровневые store/query handles фабрики
- изменения public API фабрики все еще могут широко расходиться по коду
- feature-срезы продолжают связываться с raw search model вместо более узких контрактов

Это сейчас главный remaining tech debt.

### 2. Нет явного слоя public API поверх конкретных search instances

Сейчас feature-модули часто берут из `$$mainSearch` или `$$hotelSearch` сразу:
- stores формы
- search queries
- loading/results stores
- lifecycle events

Нужен следующий уровень:
- не прятать сами search instances
- но собирать поверх них более узкие semantically named model APIs для конкретных consumers

Иначе фабрика останется “центром притяжения” даже после внутренней декомпозиции.

### 3. Есть остаточная полировка naming и contracts

Текущее состояние уже лучше, но остаются мелкие долги:
- не везде одинаково четко видна граница между internal search contracts и consumer-facing contracts
- часть query handles по-прежнему торчит наружу как raw Farfetched queries
- документация по текущему composition-слою search factory все еще легко отстает от фактического кода после частых изменений loading/ws lifecycle

Это не blocker, но это еще не финальная форма.

## Что делать дальше

### Следующий практический этап

Следующий шаг уже не про разрезание `search.ts` на еще более мелкие куски.

Следующий шаг:
- начать собирать более узкие public APIs поверх конкретных search instances

Примеры направления:
- отдельный API для search page
- отдельный API для hotel details search
- отдельный API для constructor search
- отдельный API для filters/sort consumers

Смысл:
- consumers должны зависеть не от “всей фабрики”, а от того поднабора данных и событий, который им реально нужен

### Что это даст

- уменьшится связность между feature/entity слоями и общей search factory
- станет проще сужать или переименовывать public API без широких правок
- будет легче двигаться к более строгой модульности search domain

## Обновленный приоритет

### High

- сократить число прямых consumers общей search factory
- ввести более узкие slice-level public APIs поверх `$$mainSearch` / `$$hotelSearch` / `$$constructorSearch`
- продолжить cleanup consumer contracts, чтобы наружу не торчали лишние raw query/store handles

### Medium

- усилить тесты на сложные последовательности смены `query_id`
- отполировать naming и contracts между search domain и UI consumers
- поддерживать связанную search-документацию синхронной с loading/ws lifecycle

### Low

- дополнительная внутренняя документация по новым helper/module границам
- локальная косметика naming там, где она не влияет на архитектурную связность

## Что можно делать без backend-изменений

- дальнейшая декомпозиция consumer-side API
- выделение более узких model adapters поверх search instances
- усиление unit/integration tests
- дополнительная полировка loader/search contracts
- cleanup raw query exposure наружу

## Что по-прежнему не закрыть только фронтом

Это остается за отдельным контуром backend/search protocol evolution:
- pagination
- выравнивание shape между REST и websocket
- richer server-side progress model
- стратегия partial meta / totals
- возможная server-driven search session model

## Как проверять после следующих этапов

- незавершенный поиск после submit продолжает stream без дублей подписки
- reload `/search?...` с незавершенным `query_id` корректно восстанавливает stream
- при одном `query_id` не создаются дублирующие websocket-подписки
- при новом `query_id` старая сессия закрывается сразу
- при новом `query_id` websocket client переиспользуется, если idle timeout еще не истек
- idle websocket disconnect происходит только после `30s` без активной search-подписки
- streamed results появляются до completion
- final actualize корректно перезаписывает временный streamed state
- loader показывает progress именно активного search instance
- search button блокируется только на initial request, а не на весь websocket/actualize цикл
- consumers не тянут больше API фабрики, чем им реально нужно

## Важно сохранить

Следующие рефакторы не должны менять текущее пользовательское поведение:
- streamed results должны остаться
- финальный `POST tours/search/{id}` должен оставаться authoritative
- progress bar должен остаться со сглаживанием между status updates
- смена `query_id` должна продолжать мгновенно закрывать старую websocket-сессию
