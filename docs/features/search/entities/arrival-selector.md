# Селектор направления

## Назначение
`entities/search/arrival` — это селектор направления для формы поиска туров.

Entity отвечает только за выбор страны и регионов внутри выбранного направления. Это не самостоятельная search-feature: она не запускает поиск туров и не управляет роутингом.

Что делает:
- показывает выбранную страну и регионы
- открывает и закрывает drawer/popover
- рендерит список стран
- рендерит список регионов выбранной страны
- обновляет search form после выбора страны или региона
- перезапрашивает доступные даты для пары `departure + arrival`

## Публичный API
Файл: `index.ts`

Entity экспортирует `CreateArrivalSelector`:
- `factory` — фабрика Effector-модели
- `Component` — UI-компонент, который работает с моделью, созданной этой фабрикой

Родительская feature создает модель и передает ее в компонент.

## Что делает Factory
Файл: `model.ts`

`arrivalFactory` хранит поведение селектора направления.

Входные зависимости:
- `$$searchForm`
- `$selectedArrivalCountryData`
- `$selectedArrivalRegionData`
- `getArrivalsListQuery`
- `getAvailableCalendarDatesQuery`

Что отдает наружу:
- `selectCountry`
- `selectRegion`
- `toggleArrivalRegions`
- события открытия и закрытия drawer/popover
- сторы с loading state, списком стран, выбранной страной, выбранными регионами и текущим шагом

Основное поведение:
- `selectCountry` записывает `arrival_country`
- при смене страны сбрасывает даты и ночи
- после выбора страны запускает `getAvailableCalendarDatesQuery.start`
- если у страны есть регионы, переводит UI на шаг регионов
- если регионов нет, закрывает селектор
- `selectRegion` обновляет `arrival_locations`
- `toggleArrivalRegions` переключает состояние "все регионы / выбранные регионы"

## Шаги UI
У селектора есть два шага:
- `Countries` — выбор страны
- `Regions` — выбор регионов внутри выбранной страны

Поиск по регионам живет внутри фабрики через `$regionsSearchQuery` и `$filteredRegions`.

## Что делает Component
Файл: `ui/index.tsx`

`ArrivalSelector` — responsive-entrypoint для entity.

- на телефоне рендерит `ArrivalTrigger` + `ArrivalDrawer`
- на desktop рендерит `ArrivalPopover`

Состав UI:
- `common/trigger.tsx` — кнопка с текущим выбранным направлением и loading/error state
- `common/countries-step.tsx` — список стран
- `common/regions-step.tsx` — список регионов и поиск по ним
- `desktop/popover.tsx` — desktop-обертка
- `mobile/drawer.tsx` — mobile-обертка

## Где используется
Entity подключается через `entities/search/index.ts`.

Сейчас модель создается в:
- `features/search/main-search/model.ts`

Сейчас компонент рендерится в:
- `features/search/main-search/ui/main-search-selectors.tsx`

## Что важно помнить
- Entity сама не загружает список направлений. Она читает список и loading state из `getArrivalsListQuery`.
- Entity ожидает, что список стран уже был запрошен после выбора `departure`.
- Главный side effect этой entity — держать поля `arrival_country`, `arrival_locations`, даты и ночи в консистентном состоянии.
- Если меняется контракт списка стран или регионов, сначала надо проверить `getArrivalsListQuery`, `$selectedArrivalCountryData`, `$selectedArrivalRegionData` и UI двух шагов.
