# Search Backend Tech Debt

## Цель

Этот документ фиксирует search tech debt, который желательно закрывать уже не только фронтом, а совместно с backend.

После перехода на websocket stream фронт стал быстрее и отзывчивее, но часть сложности осталась на клиенте только потому, что серверные контракты и search session model пока не дают более прямого решения.

Цель этого документа:
- отделить backend/shared search debt от frontend refactor debt
- зафиксировать, какие проблемы лучше решать на уровне API и search engine
- подготовить базу для обсуждения с backend без привязки к одному MR

## Текущие backend/shared проблемы

### 1. Нет нормальной пагинации search results

Сейчас фронт по сути вынужден работать с очень большим объемом данных сразу.

Проблемы:
- тяжелый initial/final payload
- больше нагрузка на браузер и рендер списка
- выше риск долгих actualize-ответов
- сложнее сделать действительно масштабируемый infinite scroll или page-based navigation

Что желательно:
- полноценная серверная пагинация
- понятный контракт по `page`, `per_page`, `total`, `total_pages`
- совместимость пагинации с final actualize и фильтрами

### 2. Разный shape между REST и websocket payload

Сейчас фронт уже вынужден знать, что:
- final snapshot приходит одной структурой
- websocket events приходят другой структурой
- часть данных есть только в final actualize

Проблемы:
- нужен дополнительный adapter layer на фронте
- растет риск несовпадения типов
- сложнее тестировать merge и итоговую консистентность

Что желательно:
- более единый shape между REST и websocket
- одинаковые ключи и naming для общих сущностей
- предсказуемый минимальный контракт partial result payload

### 3. `meta`, totals и filters не стримятся как полноценная модель

Сейчас websocket хорошо подходит для частичных туров и статуса выполнения, но не для полноценного server-driven search state.

Проблемы:
- фронт до completion не знает финальные totals и filters
- часть UI остается привязана к final actualize
- streamed flow и final snapshot логически разделены слишком жестко

Что желательно:
- либо частичный `meta` в stream
- либо отдельная модель incremental search summary
- либо четкий контракт, что именно authoritative только в final snapshot, а что можно доверять раньше

### 4. Бедная модель progress

Сейчас progress строится из:
- `jobs_completed`
- `jobs_total`
- `search_completed`

Этого хватает для базового progress bar, но мало для более зрелого UX.

Чего не хватает:
- стадии поиска
- причина долгой фазы
- понимание, идет ли еще наполнение результатов или уже финализация
- возможность отделить `search is running` от `results are stable enough`

Что желательно:
- richer progress semantics
- например phase/status enum на стороне backend

### 5. Нет явной server-driven модели search session

Сейчас фронт сам координирует:
- когда подписываться
- когда отписываться
- как трактовать cancelled old session
- когда делать final actualize

Проблемы:
- много session orchestration лежит на клиенте
- при усложнении search flow фронт будет еще сильнее обрастать защитной логикой

Что желательно:
- более явная search session model на backend
- понятные статусы session lifecycle
- более формальный контракт завершения и отмены

### 6. Нет явной серверной стратегии для stale / superseded query

Сейчас фронт уже умеет закрывать старую websocket-подписку, если стартовал новый `query_id`, но это в основном клиентская защита.

Проблемы:
- у фронта остается ответственность различать old/new session
- не до конца ясно, как backend трактует superseded search
- возможны лишние вычисления для поиска, который уже не нужен пользователю

Что желательно:
- серверная semantics для отмененного или устаревшего поиска
- возможность явно помечать session как superseded/cancelled
- по возможности ранняя остановка ненужного поиска

### 7. Search form helpers и search execution живут слишком раздельно

Сейчас часть search-form endpoint-ов и основной search flow выглядят как связанные, но не как одна цельная search API model.

Проблемы:
- фронту приходится вручную поддерживать консистентность полей
- сложнее эволюционировать API без знаний клиентских side effects

Что желательно:
- более цельный контракт search domain
- понятная связь между available dates, nights, filters и execution state

## Что желательно сделать на backend

### High

- добавить полноценную пагинацию для search results
- унифицировать shape между REST и websocket payload
- формализовать search session lifecycle
- формализовать semantics для cancelled / superseded search

### Medium

- расширить модель progress
- продумать partial `meta` / totals / filters в stream
- уменьшить разрыв между search-form helpers и actual search session

### Low

- полировка naming и consistency между endpoint-ами
- более удобные server-driven hints для loader/UI

## Что это даст фронту

- меньше orchestration и защитной логики в search factory
- меньше кастомного merge и adapter code
- проще типизация
- проще тестирование
- легче сделать более быстрый и устойчивый search UX
- легче масштабировать список результатов

## Что можно обсуждать как следующий этап

### 1. Pagination contract

Минимально нужно определить:
- page-based или cursor-based pagination
- как пагинация сочетается с `query_id`
- как получать следующую страницу для уже существующего search session

### 2. Unified result contract

Нужно определить:
- какой минимум полей обязателен в websocket partial result
- какие поля гарантированно совпадают с REST result item
- что может приходить только в final snapshot

### 3. Search session lifecycle

Нужно определить:
- какие статусы есть у search session
- что считается completion
- что считается cancellation
- как backend сигнализирует, что старый `query_id` уже устарел

### 4. Incremental summary model

Нужно определить:
- могут ли filters/totals/prices обновляться во время stream
- нужен ли отдельный event для incremental meta
- когда UI может считать данные достаточно стабильными

## Как использовать этот документ

Этот файл не про “все срочно переделать”.

Его задача:
- использовать как backlog для обсуждения с backend
- ссылаться на него при новых search-задачах
- постепенно переносить из него отдельные пункты в конкретные задачи и MR

## Связанный frontend документ

Фронтовый рефактор, который можно делать без backend changes, описан отдельно:
- [Search Frontend Tech Debt](./SEARCH_FRONTEND_TECH_DEBT.md)
