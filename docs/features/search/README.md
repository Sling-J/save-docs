# Search Docs

Главная точка входа в документацию по search flow.

Если задача связана с поиском туров, лучше идти в таком порядке:
1. сначала прочитать `SEARCH_FACTORY.md`
2. потом открыть нужную `feature` или `entity`
3. только после этого идти в tech debt документы

## Основная документация

- [Tour Search Factory](./SEARCH_FACTORY.md)

## Связанные entity docs

- [Departure Selector](./entities/departure-selector.md)
- [Arrival Selector](./entities/arrival-selector.md)
- [Calendar Selector](./entities/calendar-selector.md)

## Что изменилось в выборе дат

- У календаря тура есть режим гибкого вылета `+-3 дня`.
- UI-флаг хранится в search form как `is_flexible_dates`.
- В URL он сериализуется как `flex=1` и восстанавливается после перехода на `/search` или reload.
- На backend отдельный флаг не уходит:
  при выключенном режиме `begin_date_from` и `begin_date_to` равны `date_from`,
  при включенном режиме они сдвигаются на `-3` и `+3` дня от `date_from`.
- `nights_from` и `nights_to` при этом не меняются.

## Где искать код

- `shared/lib/factories/search.ts` - основная search factory
- `shared/model/api/search/` - search API и websocket flow
- `features/search/` - search scenarios и page-level search behavior
- `entities/search/` - selectors и доменные search parts

## Tech Debt

Ниже документы не про текущее поведение, а про зафиксированный техдолг и следующие этапы улучшения:

- [Search Frontend Tech Debt](./SEARCH_FRONTEND_TECH_DEBT.md)
- [Search Backend Tech Debt](./SEARCH_BACKEND_TECH_DEBT.md)
