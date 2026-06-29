# Tour Search Factory

Короткая документация по текущей search factory.

Файл: `shared/lib/factories/search.ts`

## Что это

`createSearchLogic` это общий composition-root для search instances.

Фабрика собирается из нескольких модулей:
- `search-form`
- `search-form-state`
- `search-submit`
- `search-core`
- `search-recovery`

Главные instances:
- `$$mainSearch`
- `$$hotelSearch`
- `$$constructorSearch`

## Что фабрика отдает наружу

Фабрика возвращает 4 группы API.

### 1. Lifecycle

- `start`
- `update`
- `reset`
- `validate`
- `searchActivated`
- `searchCompleted`
- `ClientSideActualizeGate`

### 2. Queries

- `getInitialSearchQuery`
- `getActualizedSearchQuery`
- `getDepartureListQuery`
- `getArrivalsListQuery`
- `getAvailableCalendarDatesQuery`
- `getNightsQuery`

### 3. Search results state

- `$toursList`
- `$filters`
- `$searchResults`
- `$searchProgressState`
- `$isSearchDataLoading`
- `$isInitSearchLoading`
- `$isAdditionalSearchDataLoading`
- `$isSearchFiltersLoading`
- `$isSearchError`

### 4. Form state

- `$$searchForm`
- `$selectedDepartureLocationData`
- `$selectedArrivalCountryData`
- `$selectedArrivalRegionData`
- `$selectedDatesText`
- `$selectedStartDate`
- `$selectedEndDate`
- `$nights`
- `$adultsCount`
- `$childrenCount`

Важно по текущему контракту формы:
- `date_from` — стартовая дата вылета
- `date_to` — дата возврата/конец диапазона
- `nights_from` и `nights_to` — длина тура в ночах
- `is_flexible_dates` — UI-флаг режима `+-3 дня`

## Что делает каждый модуль

### `search-form`

Отвечает за:
- `createForm(...)`
- default values
- базовую конфигурацию полей

Сейчас в form defaults также живет `is_flexible_dates = false`.

### `search-form-state`

Отвечает за derived state формы:
- selected departure/arrival data
- selected dates
- adults / children / nights

### `search-submit`

Отвечает за wiring:
- `start -> initial search`
- `update -> actualized search`
- `reset`
- `validate`

При сборке payload `search-submit` использует `parseSearchFormToPayload(...)`.
Там зашито текущее правило для гибкого вылета:
- если `is_flexible_dates = false`, в backend уходят `begin_date_from = date_from` и `begin_date_to = date_from`
- если `is_flexible_dates = true`, в backend уходят `date_from - 3 дня` и `date_from + 3 дня`
- `nights_from` и `nights_to` не пересчитываются

### `search-core`

Отвечает за domain state поиска:
- `$searchResults`
- `$toursList`
- `$filters`
- loading/error stores
- backend progress state
- merge initial / streamed / final results

Отдельно важно:
- `$isSearchDataLoading` отвечает за loading результатов
- `$isInitSearchLoading` отвечает только за initial request нового поиска
- `$isAdditionalSearchDataLoading` отвечает за догрузку/actualize после initial phase
- `$isSearchFiltersLoading` остается `true`, пока не завершился весь search pipeline, даже если туры уже начали отображаться

### `search-recovery`

Отвечает за continuation незавершенного поиска:
- старт websocket после initial search, если `meta.completed === false`
- восстановление websocket после SSR/hydration через `ClientSideActualizeGate`
- запуск final actualize после завершения websocket

## Основной flow

### Новый поиск

1. UI вызывает `validate`.
2. После успешной валидации consumer вызывает `start`.
3. `search-submit` собирает payload и запускает `getInitialSearchQuery.start`.
4. `search-core` пишет initial result в `$searchResults`.
5. Если `result.meta.completed === false`, `search-recovery` запускает websocket flow.
6. Пока идет только websocket/actualize phase, UI уже может запускать новый поиск повторно, потому что блокировка search button больше завязана только на initial request.

### Незавершенный поиск

1. websocket стримит partial results
2. `setSearchResults` обновляет `$searchResults`
3. `setSearchProgress` обновляет `$searchProgressState`
4. после websocket completion запускается `getActualizedSearchQuery.start`
5. final actualize перезаписывает временный streamed state финальным результатом

### Update поиска

1. consumer вызывает `update`
2. `search-submit` берет текущий `query_id`
3. запускается `getActualizedSearchQuery.start`
4. `search-core` заменяет `$searchResults` финальным ответом

### Recovery после SSR

1. если на клиенте уже есть незавершенный `$searchResults`
2. UI открывает `ClientSideActualizeGate`
3. `search-recovery` повторно поднимает websocket
4. после completion снова идет final actualize

## Что важно помнить

### Query и payload по датам теперь не совпадают один в один

- В query/search form хранится пользовательское состояние:
  `date_from`, `date_to`, `night`, `flex`
- В backend payload уходят вычисленные поля:
  `begin_date_from`, `begin_date_to`, `nights_from`, `nights_to`
- `flex=1` нужен для восстановления UI-состояния после `/search` и reload,
  но backend сейчас использует не его, а уже вычисленный диапазон `begin_date_*`

Пример без гибкого вылета:
- `date_from = 2026-06-01`
- `flex` отсутствует
- `begin_date_from = 2026-06-01`
- `begin_date_to = 2026-06-01`

Пример с гибким вылетом:
- `date_from = 2026-06-01`
- `flex = 1`
- `begin_date_from = 2026-05-29`
- `begin_date_to = 2026-06-04`

### `start` и `update` это не одно и то же

- `start` это новый initial search
- `update` это повторный search по уже существующему `query_id`

### Источник истины по результатам

- partial websocket data нужна для раннего показа туров
- финальный `POST tours/search/{id}` остается authoritative результатом

### Search websocket session

- search websocket больше не создает новый `Pusher` client на каждый `query_id`
- используется lazy singleton client для search domain
- при новом `query_id` старая search-подписка снимается, а сам websocket client переиспользуется
- если активной подписки нет, запускается idle timeout `30s`
- если за это время новый websocket search не стартовал, singleton client делает `disconnect()`

Что это дает:
- меньше полных reconnect между повторными поисками
- старые websocket events по предыдущему `query_id` перестают влиять на актуальный search state
- websocket не поднимается вообще, пока search flow не вошел в websocket phase

### Progress

- `$searchProgressState` это backend-truth progress
- display smoothing живет отдельно в loader model

Что лежит в `$searchProgressState`:
- `hasStatus` показывает, приходил ли хотя бы один `TOUR_SEARCH_STATUS`
- `jobsTotal` и `jobsCompleted` приходят из backend status events
- `exactProgress` это точный backend percent, который считается из `jobsCompleted / jobsTotal`
- `searchCompleted` показывает, что поиск завершен

Как это обновляется в factory:
- на `start` и `update` `search-core` сбрасывает progress в initial state
- пока не пришел первый websocket status, progress остается `0%`
- каждый `setSearchProgress` пересчитывает `$searchProgressState` через `getSearchProgressStateFromWs(...)`
- если initial search уже вернул `meta.completed === true`, `search-core` сразу ставит completed-state без промежуточного websocket progress
- после `getActualizedSearchQuery.finished.success` progress тоже принудительно становится completed-state

Что важно:
- factory не делает UI-анимацию progress bar
- factory хранит только точное backend-состояние
- до первого статуса нет "фейкового" backend progress, только `0%`

### Loading stores

- `$isSearchDataLoading` нужен для общего loading результатов
- `$isInitSearchLoading` нужен для блокировки search button только на этапе initial request
- `$isAdditionalSearchDataLoading` нужен для состояния "результаты уже есть, но search еще доактуализируется"
- `$isSearchFiltersLoading` нужен для UI фильтров, которые могут появиться раньше полного завершения поиска

Практический смысл `$isSearchFiltersLoading`:
- туры могут уже появиться на экране
- filters/meta могут еще не быть финальными
- поэтому hotel/budget controls можно показать заранее ради визуальной целостности
- но редактировать их до завершения всего search pipeline нельзя, поэтому UI должен держать их disabled, пока `$isSearchFiltersLoading === true`

Практический смысл `$isInitSearchLoading`:
- search button блокируется только на initial request нового поиска
- во время websocket/actualize phase кнопку поиска можно не блокировать
- это позволяет запускать новый поиск, не дожидаясь полного завершения предыдущего stream/actualize цикла

### Loader

Loader больше не ориентируется на `max` между поисками.
Он использует:
- `searchActivated`
- `searchCompleted`
- `$searchProgressState`

Фактическая логика progress bar живет в `shared/ui/molecules/search-loader/*`.

Как loader выбирает источник progress:
- `searchActivated` у конкретного instance (`main`, `hotel`, `constructor`) помечает active search
- если поиск был инициализирован на SSR и уже есть незавершенный `$searchResults`, loader может пометить active search на клиенте через `ClientSideActualizeGate.open`
- loader читает `$searchProgressState` только активного instance
- `searchCompleted` или `reset` очищает active search, чтобы старый instance больше не влиял на loader

Как работает отображаемый progress:
- если `searchCompleted === true` или `exactProgress >= 100`, loader сразу показывает `100%`
- если `hasStatus === false`, loader может включить отдельный pre-status режим
- после первого `TOUR_SEARCH_STATUS` loader берет точное значение как `currentProgress`
- затем loader считает `targetProgress` как "следующий backend шаг минус 1%", но не выше `99%`
- между backend status updates loader анимирует progress по `+1` каждые `200ms`

Pre-status режим:
- этот режим нужен не для initial search request на SSR, а для клиентской websocket phase
- если поиск начат прямо на клиенте, pre-status стартует после `searchActivated`
- если поиск пришел уже гидратированным с SSR и `meta.completed === false`, pre-status стартует на клиенте после `ClientSideActualizeGate.open`
- пока websocket уже активен, но первый `TOUR_SEARCH_STATUS` еще не пришел, loader плавно двигается от `0%` до `13%`
- `13%` это ceiling для pre-status режима, чтобы первый реальный backend status почти всегда был выше текущего display progress
- как только приходит первый `TOUR_SEARCH_STATUS`, loader выключает pre-status и переключается на обычную backend-driven логику

Пример для client-side поиска:
- пользователь уже находится на `/search` и запускает новый поиск
- `searchActivated` сразу помечает active search
- до первого `TOUR_SEARCH_STATUS` progress идет `0% -> 13%`
- пришел статус `jobs_total = 4`, `jobs_completed = 1`
- backend-truth progress становится `25%`
- loader мгновенно переключается на `25%`, затем плавно идет до `49%`
- следующий статус с `jobs_completed = 2` переводит progress в `50%`

Пример для SSR/hydration поиска:
- пользователь запускает поиск на главной и попадает на `/search`
- initial `POST tours/search` уже выполнен на SSR и вернул `meta.completed === false`
- после hydration `MainSearch` открывает `ClientSideActualizeGate`
- `search-recovery` на клиенте поднимает websocket
- loader в этот же момент включает pre-status `0% -> 13%`, если `hasStatus === false`
- после первого `TOUR_SEARCH_STATUS` loader переключается на обычную progress math
- `100%` показывается только на completed-state, а не потому что pre-status дошел до потолка

Зачем это разделение:
- backend progress остается детерминированным и тестируемым в factory
- визуальное сглаживание не влияет на search domain state
- несколько search instances не спорят за один progress bar через неявный `max`

## Search instances

### `$$mainSearch`

Используется для основного поиска туров.

Параметры:
- `data.grouped = true`
- `data.key_by = "hotel"`
- `query.include = "filters,hotel,tour_operator"`

Где используется:
- `features/search/main-search/model.ts`
- `pagesLayer/search/model.ts`
- `features/search/tour-search-filters/model.ts`
- `features/search/tour-search-sort/model.ts`
- `entities/search/last-seen/model.tsx`

Сценарий:
- пользователь валидирует форму на главной
- query уходит на `/search`
- на странице `/search` search form парсится из query
- затем запускается `start`
- дальше идет `initial -> websocket -> final actualize`

Как быстро воспроизвести:
1. Открыть главную страницу.
2. Заполнить основной поиск.
3. Перейти на `/search`.
4. Проверить initial loading, затем partial results и финальный список.

### `$$hotelSearch`

Используется на hotel details flow.

Параметры:
- `query.include = "hotel,room,tour_operator,meal,airlines"`
- `query.sort_by = price`
- `query.sort_order = asc`

Где используется:
- `features/hotels/hotel-search/model.ts`
- `widgets/hotel-details/model/*`
- `widgets/hotel-details/ui/*`

Сценарий:
- открывается страница конкретного отеля
- сначала грузятся hotel details
- hotel id подставляется в поле `hotels`
- форма валидируется уже в контексте конкретного отеля
- затем запускается `start`

Как быстро воспроизвести:
1. Открыть страницу отеля `/oteli/[slug]`.
2. Дождаться загрузки hotel details.
3. Изменить даты или состав туристов.
4. Запустить поиск по этому отелю.

### `$$constructorSearch`

Используется в constructor flow.

Параметры:
- `data.grouped = true`
- `data.key_by = "hotel"`
- `data.per_page = 10`
- `query.include = "filters,hotel,tour_operator"`

Где используется:
- `features/constructor/constructor-search/model.ts`
- `widgets/editor/ui/parser-search/index.tsx`

Сценарий:
- constructor получает query, где arrival/departure могут прийти кодами
- сначала code values резолвятся в реальные ids
- если дат нет, отдельно подтягивается календарь
- после этого форма собирается полностью
- затем запускается `start`

Как быстро воспроизвести:
1. Открыть constructor flow с query-параметрами.
2. Проверить, что departure/arrival сначала резолвятся из кодов.
3. Если даты не переданы, проверить автоподстановку первой доступной даты.
4. Проверить запуск поиска после сборки формы.

## Что смотреть по сценариям

Если нужно быстро понять user flow, обычно начинать стоит не с `search-mappers.ts`, а с model-обвязки вокруг конкретного instance:
- main search: `features/search/main-search/model.ts`
- hotel search: `features/hotels/hotel-search/model.ts`
- constructor search: `features/constructor/constructor-search/model.ts`

Там видно:
- кто вызывает `validate`
- кто вызывает `start` или `update`
- как query парсится в форму
- где открывается `ClientSideActualizeGate`

## Где смотреть дальше

Если нужно разбираться глубже:
- orchestration: `shared/lib/factories/search-mappers.ts`
- results/progress/loading: `shared/lib/factories/create-search-core.ts`
- recovery flow: `shared/lib/factories/create-search-recovery.ts`
- form config: `shared/lib/factories/create-search-form.ts`
- form derived state: `shared/lib/factories/create-search-form-state.ts`
- submit/update wiring: `shared/lib/factories/create-search-submit-flow.ts`
- ws session: `shared/model/api/search/ws-session.ts`

## Что уже неактуально

У search factory больше нет смысла воспринимать ее как один огромный файл со всей логикой поиска внутри.

Сейчас проблема не в этом, а в том, что у нее все еще много прямых consumers по проекту.
