# Site Performance Plan

## Цель

Этот документ фиксирует практический план расследования и ускорения сайта.

Фокус:
- долгие SSR-ответы
- медленная загрузка `/search` и связанных страниц
- возможный рост server-side нагрузки из-за большого Effector scope
- тяжёлые search response
- инфраструктурные причины деградации после аптайма

## Текущие гипотезы

По текущему коду и search docs наиболее вероятна не одна причина, а комбинация факторов:

1. SSR делает слишком много работы на один запрос.
2. `serialize(scope)` может быть дорогим на тяжёлых страницах.
3. в search flow слишком большие response и слишком много данных сериализуется в `pageProps.values`
4. общий `getPageProps` делает лишние запросы даже там, где они не нужны
5. backend search contract сам по себе тяжёлый: pagination meta неполная, final actualize остаётся обязательным
6. production runtime может деградировать со временем из-за memory/cpu pressure

## Подтвержденные риски в коде

### 1. Общий SSR helper перегружен

Файл: `shared/config/get-page-props.ts`

Сейчас каждый SSR-запрос:
- создаёт `fork()`
- выполняет общие `allSettled(...)`
- выполняет page-specific `allSettled(...)`
- сериализует весь scope через `serialize(scope)`
- чистит scope через `clearNode(scope)` в `finally`

Риски:
- дорогой server-side execution
- дорогая сериализация
- возможный рост памяти без корректного cleanup

### 2. Общий SSR helper делает лишние запросы

Сейчас `getPageProps` всегда вызывает:
- `getLocationsSelectableQuery.start`
- `getContactsQuery.start`

Это увеличивает стоимость почти любой SSR-страницы, даже если эти данные не нужны для первого рендера.

### 3. Search payload слишком большой

Файл: `shared/lib/helpers/form/search.ts`

Сейчас дефолтное значение:
- `per_page: 9999`

Это повышает риск:
- тяжёлого initial search response
- тяжёлого final actualize response
- большого Effector scope
- большого HTML/JSON payload от Next SSR

### 4. Home SSR содержит прямой дубль

Файл: `pagesLayer/home/model.ts`

Есть два одинаковых `sample`, которые слушают `startHomePageLogic` и бьют в один и тот же target.

Риск:
- дублированные запросы
- лишняя SSR-работа
- лишняя нагрузка на backend и scope

### 5. HTTP timeout слишком большой

Файл: `shared/config/api/http-client.ts`

Сейчас:
- `timeout: 1000 * 500`

Это означает, что подвисший backend может держать SSR очень долго вместо быстрого fail-fast.

### 6. Search docs подтверждают backend debt

Документы:
- `docs/features/search/SEARCH_FACTORY.md`
- `docs/features/search/SEARCH_FRONTEND_TECH_DEBT.md`
- `docs/features/search/SEARCH_BACKEND_TECH_DEBT.md`

Подтверждённые проблемы:
- перегруженная search factory
- тяжёлые response
- отсутствие нормальной pagination
- различие между websocket response и final REST response
- обязательный final actualize

## Цель

Нужно не просто "ускорить страницу", а разделить проблему по слоям:

1. где тормозит SSR orchestration
2. где тормозит backend/search
3. где тормозит `serialize(scope)`
4. где есть инфраструктурная деградация со временем

Без этого легко потратить время на рефактор, который улучшит архитектуру, но не даст заметного выигрыша в latency.

## Направления работы

### Направление 1. Сначала замеры

#### Что измерять в `getPageProps`

Для каждого SSR-запроса фиксировать:
- route
- общее время `getPageProps`
- время `getLocationsSelectableQuery.start`
- время `getContactsQuery.start`
- время `setDefaultDeparture`, если он вызывается
- время каждого `asyncEvent`
- время `serialize(scope)`
- размер `JSON.stringify(values).length`
- `process.memoryUsage().heapUsed`

#### Где измерять

Основная точка:
- `shared/config/get-page-props.ts`

Дополнительно на тяжёлых страницах:
- `pagesLayer/search/index.tsx`
- `pagesLayer/s/index.tsx`
- `pagesLayer/oteli/[hotelSlug]/index.tsx`
- `pagesLayer/home/index.tsx`

#### В каком виде логировать

Логи должны быть структурированными.

Пример:

```ts
console.info("[SSR_TIMING]", {
  route,
  totalMs,
  serializeMs,
  valuesSize,
  heapUsed,
  events: [
    { name: "getLocationsSelectableQuery", ms: 120 },
    { name: "getContactsQuery", ms: 40 },
    { name: "$$mainSearchModel.startSearch", ms: 980 },
  ],
});
```

#### Что это даст

После первых замеров станет видно:
- действительно ли дорог `serialize(scope)`
- какие страницы самые тяжёлые
- какой event чаще всего съедает время
- растёт ли heap на длинном аптайме

## Этап 1. Быстрые улучшения

Это изменения с высоким ROI и низким риском.

### 1. Удалить дублирующий `sample` на home

Файл:
- `pagesLayer/home/model.ts`

Ожидаемый эффект:
- убрать лишние SSR-запросы
- сократить latency home page
- снизить нагрузку на constructor/search flow

### 2. Сделать `getPageProps` селективным

Файл:
- `shared/config/get-page-props.ts`

Идея:
- не грузить `locations` и `contacts` всегда
- добавить флаги, например:
  - `withHeaderLocations`
  - `withContacts`
  - `withDefaultDeparture`

Ожидаемый эффект:
- уменьшить SSR overfetch
- убрать постоянную стоимость с простых страниц

### 3. Снизить timeout для SSR API

Файл:
- `shared/config/api/http-client.ts`

Идея:
- уменьшить timeout до более реалистичного значения
- при необходимости разделить timeout для:
  - SSR critical requests
  - client search requests
  - background requests

Ожидаемый эффект:
- зависший backend не будет держать страницу сотни секунд
- быстрее проявится реальная ошибка или fallback

### 4. Включить временные server timings

Файлы:
- `shared/config/get-page-props.ts`
- при необходимости page-level SSR файлы

Ожидаемый эффект:
- быстро получить реальную картину без глубокого рефактора

## Этап 2. Оптимизация SSR

После замеров нужно уменьшать цену SSR-запроса.

### 1. Пересмотреть SSR стратегию `/search`

Файл:
- `pagesLayer/search/index.tsx`

Сейчас SSR поднимает search flow, и в этой части нужно оптимизировать не сам факт `initialize`, а цену первого ответа и объём данных, которые попадают в SSR.

Фокус для `/search`:
- уменьшить объём `response` на первом SSR
- минимизировать сериализуемые store values
- не тянуть лишние derived stores в `pageProps.values`
- проверить, какие `meta` и `include` действительно нужны на первом SSR

Отдельно нужно различать два типа данных:
- request params: что фронт отправляет на backend в search-запросе
- response: что backend возвращает в initial/final search response и что потом сериализуется в SSR

### 2. Минимизировать сериализуемый scope

Нужно понять:
- какие именно stores попадают в `serialize(scope)`
- какие из них реально нужны для hydration
- какие derived/temporary stores можно не сериализовать

Цель:
- уменьшить `valuesSize`
- уменьшить время `serialize(scope)`
- уменьшить hydration payload

### 3. Проверить тяжёлые route families

Приоритетные страницы:
- `/search`
- `/s/[...slug]`
- `/oteli/[hotelSlug]`
- `/`

Для каждой страницы нужно ответить:
- какие SSR events она запускает
- какие API запросы реально нужны для первого рендера
- что можно отложить на клиент

## Этап 3. Оптимизация search flow

Это уже не только вопрос SSR, а вопрос цены search domain как такового.

### 1. Нормализовать pagination params

Файл:
- `shared/lib/helpers/form/search.ts`

Backend уже умеет ограничивать размер выдачи через `per_page`, но для фронта этого пока недостаточно без полноценной pagination meta.

Нужно:
- пересмотреть дефолтный `per_page`
- проверить, что реально нужно для initial screen
- отделить initial visible results от полного набора
- подготовить фронт к работе с page-based или cursor-based pagination

Это один из самых вероятных источников:
- тяжёлого backend response
- большого Effector scope
- большого serialized payload

### 2. Упростить first search payload

Файлы:
- `shared/lib/helpers/search.ts`
- `shared/lib/factories/search.ts`

Нужно проверить:
- все ли request params действительно обязательны на первом запросе
- все ли `include` нужны для SSR
- можно ли уменьшить initial response 
- можно ли разнести "initial list data" и "advanced filters/meta"

### 3. Стабилизировать search architecture

Нужно держать search domain управляемым для следующих задач:
- pagination
- уменьшение SSR serialization
- упрощение contracts между search model, loader и results
- более безопасные изменения в orchestration без широких правок по consumers

## Этап 4. Работа с backend

Часть проблемы фронтом не закрывается.

### 1. Контракт пагинации

Нужно обсудить с backend:
- page-based или cursor-based pagination
- какие pagination meta backend возвращает вместе с результатами:
  `page`, `per_page`, `total`, `total_pages`, `has_next` или cursor fields
- как pagination сочетается с `query_id`
- как получать next page для уже созданной search session

Цель:
- убрать огромные initial/final payload'ы

### 2. Единый контракт результатов

Нужно выровнять:
- websocket partial result shape
- final REST result shape

Цель:
- меньше adapter/merge complexity на фронте
- меньше лишних преобразований

### 3. Более богатая модель прогресса

Сейчас progress слишком бедный:
- `jobs_total`
- `jobs_completed`
- `search_completed`

Нужно обсудить:
- phases
- search status enum
- признаки "results are usable" vs "search still running"

### 4. Контракт жизненного цикла сессии

Нужно зафиксировать на backend:
- cancellation
- superseded search
- stale query semantics

Это уменьшит сложность search orchestration на фронте.

## Этап 5. Инфраструктура и runtime

Нужно параллельно проверить production runtime.

### 1. Ресурсы pod

Нужно проверить и настроить:
- `resources.requests`
- `resources.limits`
- `replicas >= 2`
- `readinessProbe`
- `livenessProbe`

Цель:
- уменьшить latency spikes
- убрать деградацию одного pod под нагрузкой
- снизить риск, что новый deploy временно "лечит" сайт просто рестартом процесса

### 2. Мониторинг runtime

Нужно собрать:
- memory usage pod
- cpu usage pod
- restarts
- response time SSR routes
- error rate backend requests

Отдельно важно проверить:
- становится ли latency хуже с аптаймом
- растёт ли heap
- есть ли корреляция между slow pages и memory pressure

### 3. Сравнение до/после deploy

Нужно проверить:
- latency до deploy
- latency сразу после deploy
- latency через несколько часов/дней аптайма

Если после deploy стабильно лучше, это сильный признак:
- memory accumulation
- runtime degradation
- resource starvation

## Практический порядок выполнения

### Шаг 1

Добавить измерения в SSR и собрать логи на:
- `/`
- `/search`
- `/s/[...slug]`
- `/oteli/[hotelSlug]`

### Шаг 2

Исправить quick wins:
- убрать дубль на home
- сделать `getPageProps` селективным
- уменьшить timeout

### Шаг 3

Повторить замеры и сравнить:
- total SSR ms
- serialize ms
- values size
- memory usage

### Шаг 4

Если главный вклад в latency даёт search SSR:
- уменьшать initial payload для `/search`
- сокращать размер `pageProps.values` и `serialize(scope)`
- пересматривать набор `include` и данных первого SSR-ответа

### Шаг 5

Если главный вклад даёт backend:
- запускать backend workstream по pagination и search contract
- отдельно пересматривать contract первого search response, если payload остаётся тяжёлым без пользы для initial screen

### Шаг 6

Если деградация зависит от времени жизни pod:
- исправлять infra/runtime

## Критерии успеха

План можно считать успешным, если:

1. стало понятно, где именно тратится время на SSR
2. размер serialized scope измерен и контролируется
3. простые страницы перестали платить за лишние SSR запросы
4. home page перестала делать дублированную работу
5. `/search` больше не тянет чрезмерный payload на первом SSR
6. production не деградирует заметно со временем жизни pod

## Рекомендуемые первые задачи

Самые первые задачи, которые стоит взять в работу:

1. Добавить structured timing logs в `shared/config/get-page-props.ts`
2. Удалить дублирующий `sample` в `pagesLayer/home/model.ts`
3. Сделать общие SSR загрузки в `getPageProps` опциональными
4. Пересмотреть `timeout` в `shared/config/api/http-client.ts`
5. Замерить размер `pageProps.values` для `/search`, `/s/[...slug]`, `/oteli/[hotelSlug]`, `/`
6. Подготовить отдельный backend discussion по pagination/search session contract
