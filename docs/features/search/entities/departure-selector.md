# Селектор города вылета

## Назначение
`entities/search/departure` — это селектор города вылета, который используется внутри форм поиска туров.

Это не отдельная search-фича. Эта entity отвечает только за:
- отображение выбранного города вылета
- открытие UI селектора
- рендер списка городов вылета
- обновление search form после выбора города

## Публичный API
Файл: `index.ts`

Entity экспортирует `CreateDepartureSelector`:
- `factory` — фабрика Effector-модели
- `Component` — UI-компонент, который работает с моделью, созданной этой фабрикой

Родительская feature создает модель и передает ее в компонент.

## Что делает Factory
Файл: `model.ts`

`departureFactory` содержит поведение селектора.

Входные зависимости:
- `$$searchForm`
- `$selectedDepartureLocationData`
- `$isMainSearch`
- `getDepartureListQuery`
- `getArrivalsListQuery`
- `getAvailableCalendarDatesQuery`

Что отдает наружу:
- `selectDeparture`
- события открытия и закрытия drawer/popover
- сторы с open state, loading state, списком городов вылета и выбранным городом

Основное поведение при `selectDeparture`:
- записывает `departure_location`
- сбрасывает `date_from`, `date_to`, `nights_from`, `nights_to`
- закрывает UI селектора

Дополнительное поведение зависит от контекста поиска:
- если `$isMainSearch = true`, селектор сбрасывает `arrival_country` и `arrival_locations`, сбрасывает состояние календарного query и запрашивает новый список прилетов
- если `$isMainSearch = false`, селектор сохраняет текущий arrival-контекст и запрашивает доступные даты календаря для текущей пары arrival/departure

## Что делает Component
Файл: `ui/index.tsx`

`DepartureSelector` — это responsive-entrypoint для entity.

- на телефоне рендерит `DepartureTrigger` + `DepartureDrawer`
- на desktop рендерит `DeparturePopover`

Состав UI:
- `common/trigger.tsx`: кнопка с текущим выбранным городом вылета и loading state
- `common/content.tsx`: список городов вылета, вызывает `selectDeparture(id)`
- `desktop/popover.tsx`: desktop-обертка
- `mobile/drawer.tsx`: mobile-обертка

## Где используется
Entity подключается через `entities/search/index.ts`.

Сейчас модель создается в:
- `features/search/main-search/model.ts`
- `features/hotels/hotel-search/model.ts`

Сейчас компонент рендерится в:
- `features/search/main-search/ui/main-search-selectors.tsx`
- `features/hotels/hotel-search/ui/hotel-search-selectors.tsx`

## Main Search и Hotel Search
- В main search используется `$isMainSearch = true`, поэтому при смене города вылета сбрасывается выбор прилета и заново загружается список доступных прилетов.
- В hotel search используется `$isMainSearch = false`, поэтому при смене города вылета сохраняется hotel-flow и вместо этого заново загружается доступность календаря.

## Что важно помнить
- Эта entity сама не запрашивает список вылетов. Она читает список и loading state из `getDepartureListQuery`.
- Эта entity не управляет роутингом и запуском поиска. Это остается на уровне feature-моделей.
- Главный side effect этой entity — поддерживать search form в консистентном состоянии после смены города вылета.
