# Селектор дат

## Назначение
`entities/search/calendar` — это селектор дат и ночей для формы поиска туров.

Entity не запускает сам поиск туров. Она отвечает за выбор дат, синхронизацию ночей и за работу с доступностью календаря для уже выбранных `departure` и `arrival`.

Что делает:
- показывает выбранный диапазон дат
- открывает и закрывает drawer/popover
- рендерит календарь с доступными и недоступными датами
- хранит и переключает режим гибкого вылета `+-3 дня`
- после выбора стартовой даты запрашивает доступные ночи
- после выбора конечной даты записывает `date_to`, `nights_from`, `nights_to`

## Публичный API
Файл: `index.ts`

Entity экспортирует `CreateCalendarSelector`:
- `factory` — фабрика Effector-модели
- `Component` — UI-компонент, который работает с моделью, созданной этой фабрикой

Родительская feature создает модель и передает ее в компонент.

## Что делает Factory
Файл: `model.ts`

`calendarFactory` хранит поведение селектора дат.

Входные зависимости:
- `$$searchForm`
- `$selectedDepartureLocationData`
- `$selectedArrivalCountryData`
- `getAvailableCalendarDatesQuery`
- `getNightsQuery`

Что отдает наружу:
- `selectDate`
- `setFlexibleDates`
- события открытия и закрытия drawer/popover
- сторы с loading/error state
- сторы с выбранными датами, текстом диапазона и disabled dates

Основное поведение:
- `getAvailableCalendarDatesQuery` дает список доступных дат для пары `departure + arrival`
- `getNightsQuery` дает доступные ночи для уже выбранной стартовой даты
- первый клик по дате выставляет `date_from` и сбрасывает `date_to`
- после первого клика фабрика запускает `getNightsQuery.refresh`
- второй клик выставляет `date_to` и считает `nights_from/nights_to`
- если пользователь выбирает новую стартовую дату, старый конец диапазона сбрасывается
- переключатель `+-3 дня` пишет булевый флаг в `$$searchForm.fields.is_flexible_dates`
- сам календарь не меняет выбор дат из-за этого флага:
  `date_from`, `date_to`, `nights_from`, `nights_to` остаются теми же,
  флаг влияет только на итоговый search payload

Текущее правило интеграции с search payload:
- без `+-3 дня` backend получает одну и ту же дату в `begin_date_from` и `begin_date_to`
- с `+-3 дня` backend получает диапазон `date_from - 3 дня` / `date_from + 3 дня`

Важно: отдельной entity или factory для `nights` в проекте сейчас нет. Логика запроса ночей живет внутри `calendarFactory`.

## Что делает Component
Файл: `ui/index.tsx`

`CalendarSelector` — responsive-entrypoint для entity.

- на телефоне рендерит `CalendarTrigger` + `CalendarDrawer`
- на desktop рендерит `CalendarPopover`

Состав UI:
- `common/trigger.tsx` — кнопка с текущим диапазоном дат и loading/error state
- `common/calendar.tsx` — сам календарь
- `common/date-display.tsx` — отображение выбранных дат
- `common/flexible-dates-toggle.tsx` — свитчер режима `+-3 дня`
- `desktop/popover.tsx` — desktop-обертка
- `mobile/drawer.tsx` — mobile-обертка

## Где используется
Entity подключается через `entities/search/index.ts`.

Сейчас модель создается в:
- `features/search/main-search/model.ts`
- `features/hotels/hotel-search/model.ts`

Сейчас компонент рендерится в:
- `features/search/main-search/ui/main-search-selectors.tsx`
- `features/hotels/hotel-search/ui/hotel-search-selectors.tsx`

## Что важно помнить
- Entity сама не запрашивает календарь "из воздуха". Она ожидает, что `departure` и `arrival` уже выбраны.
- Если меняется контракт календаря или ночей, сначала надо проверить `getAvailableCalendarDatesQuery`, `getNightsQuery` и правила расчета `disabledDates`.
- Главный side effect этой entity — держать `date_from`, `date_to`, `nights_from` и `nights_to` в консистентном состоянии.
- `is_flexible_dates` — это дополнительный UI-state формы, а не замена `date_from/date_to`.
