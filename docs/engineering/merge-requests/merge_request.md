# Stream search results, fix websocket flow, and update search documentation

## Что сделано

- Переведен tour search на потоковую выдачу через websocket:
  - подключено событие `TOUR_SEARCH_RESULTS`
  - туры теперь появляются на фронте сразу по мере прихода от backend, без ожидания полного завершения поиска
- `TOUR_SEARCH_STATUS` типизирован и используется как источник реального прогресса поиска:
  - `jobs_completed / jobs_total`
  - `search_completed` завершает websocket flow и запускает финальный actualize
- Сохранен финальный `POST tours/search/{id}` как authoritative дочитка:
  - после websocket completion фронт все равно получает финальный консистентный snapshot поиска
  - `meta`, фильтры, цены и totals берутся из финального ответа backend
- Убрана race condition с websocket-подписками:
  - при одном и том же `query_id` больше не стартуют дублирующие `stream`-подписки
  - это закрывает кейс, когда на `/search` или после reload открывалось несколько socket-соединений на один канал
- Добавлена очистка старой websocket-сессии при смене `query_id`:
  - если новый поиск стартует до завершения предыдущего, старая подписка сразу закрывается
  - cancelled-результат старого websocket не запускает лишний final actualize
- Обновлен progress loader:
  - реальный progress по-прежнему строится на `jobs_completed / jobs_total`
  - до первого `TOUR_SEARCH_STATUS` progress остается `0%`
  - после получения статуса progress bar плавно добегает до следующего шага минус `1%`
  - при следующем реальном статусе progress сразу снапается в точное значение шага
  - на completion progress становится `100%`
- Обновлены типы websocket payload:
  - `TOUR_SEARCH_RESULTS` типизирован как payload с `message.data`
  - `TOUR_SEARCH_STATUS` типизирован как payload с `message.data.search_completed`, `jobs_total`, `jobs_completed`
- Актуализирована документация `SEARCH_FACTORY.md` под новый flow
- Добавлены и обновлены unit-тесты на:
  - streaming partial results
  - real websocket progress
  - отсутствие дублей подписки на один `query_id`
  - корректное закрытие старой подписки при переключении на новый `query_id`
  - расчет display-progress для плавного добегания между реальными шагами

## Флоу как проверить

1. Открыть основной поиск и сделать новый search по направлению, где backend возвращает незавершенный `query_id`.
2. Перейти на `/search` и открыть `Network -> WS`.
3. Убедиться, что создается одно websocket-соединение `stream` на канал `tour-search.{queryId}`.
4. Убедиться, что карточки туров начинают появляться до завершения всех jobs, а не только после финального actualize.
5. Проверить progress bar:
   - до первого `TOUR_SEARCH_STATUS` он остается на `0%`
   - после первого статуса снапается в реальный шаг
   - затем плавно добегает до следующего шага минус `1%`
   - при следующем статусе сразу принимает точное значение шага
6. Дождаться `search_completed = true`.
7. Убедиться, что после завершения websocket запускается финальный `POST tours/search/{id}`.
8. Убедиться, что после финального actualize:
   - progress доходит до `100%`
   - список не пропадает и остается консистентным
   - фильтры, цены и totals корректно отображаются
9. Повторить сценарий с reload страницы `/search?...`.
10. Убедиться, что после reload не появляется несколько socket-соединений на один и тот же `query_id`.
11. Запустить новый поиск до завершения предыдущего.
12. Убедиться, что старая websocket-подписка закрывается сразу, и в `Network -> WS` остается только актуальная подписка на новый `query_id`.
13. Убедиться, что после смены `query_id` не уходит лишний final actualize по старому поиску.

## Критерии приемки

- Туры начинают отображаться по мере прихода `TOUR_SEARCH_RESULTS`, без ожидания полного завершения поиска.
- Progress строится по реальным `jobs_completed / jobs_total`, а не по полностью синтетическому таймеру.
- До первого `TOUR_SEARCH_STATUS` progress остается на `0%`.
- Между реальными статусами progress bar плавно добегает только до следующего шага минус `1%`.
- При одном `query_id` не создаются дублирующие websocket-подписки.
- При смене `query_id` старая websocket-подписка закрывается сразу и не остается висеть в фоне.
- После `search_completed = true` фронт делает финальный `POST tours/search/{id}`.
- После финального actualize loading корректно снимается, progress становится `100%`.
- Фильтры, цены, `packages_total`, `hotels_total` и остальной `meta` после завершения поиска остаются корректными.
- Cancelled-завершение старого websocket не запускает лишний actualize и не ломает pending нового запроса.

## Флоу документации

- Создана директория `docs/` как единая точка входа во внутреннюю документацию проекта.
- Документация по search вынесена в `docs/features/search/` и собрана вокруг одного search entrypoint.
- Добавлены проектные entrypoint-документы:
  - `docs/project/OVERVIEW.md`
  - `docs/project/ARCHITECTURE.md`
- Добавлены отдельные документы по техдолгу:
  - `docs/features/search/SEARCH_FRONTEND_TECH_DEBT.md`
  - `docs/features/search/SEARCH_BACKEND_TECH_DEBT.md`
- Локальные `README.md` из `entities/search/*` вынесены из кода в `docs/features/search/entities/`.
- Корневой `README.md` сокращен до GitLab-friendly entrypoint и теперь ведет в `docs/`.
- `AGENTS.md` упрощен до короткого repo guide для новых AI-сессий.
- Search docs index обновлен так, чтобы:
  - основная документация читалась первой
  - tech debt документы были вынесены ниже отдельным блоком
