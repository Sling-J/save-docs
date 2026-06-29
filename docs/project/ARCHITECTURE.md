# Project Architecture

## Зачем нужен этот файл

Этот файл нужен как практическая карта проекта для нового разработчика или новой ИИ-сессии.

Цель:
- быстро понять, где живет логика
- не тратить время на случайный обход репозитория
- сразу идти в правильный слой и правильные точки входа

## Краткая модель проекта

Проект построен на:
- `Next.js 14` с `Pages Router`
- `React 18`
- `TypeScript`
- `Effector`
- `@farfetched/core`
- `effector-forms`
- `Feature-Sliced Design`

Главная идея:
- `pages/` это route entrypoints
- `pagesLayer/` это реализации страниц
- ниже идут слои `widgets -> features -> entities -> shared`

Рабочее правило импортов:
- `pages/pagesLayer -> widgets -> features -> entities -> shared`

## Основные слои

### `pages/`

Что здесь:
- route entrypoints для Next.js

Что искать здесь:
- какой route соответствует странице
- какой модуль из `pagesLayer` подключается наружу

Что не искать здесь:
- сложную бизнес-логику

### `pagesLayer/`

Что здесь:
- реальные реализации страниц
- page composition
- SSR-aware orchestration страницы

Что искать здесь:
- что именно рендерит конкретная страница
- какие widgets/features собирают экран
- page-level server/client flow

### `widgets/`

Что здесь:
- крупные композиционные UI-блоки

Что искать здесь:
- если экран собран из нескольких feature/entity частей
- если нужен layout-level или section-level UI

### `features/`

Что здесь:
- пользовательские сценарии
- orchestration вокруг конкретного действия пользователя

Что искать здесь:
- form submission
- search filters
- sort
- booking action
- login flow

Правило:
- если логика описывает пользовательский сценарий, сначала смотри `features/`

### `entities/`

Что здесь:
- доменные сущности и их локальная логика

Что искать здесь:
- selector-ы
- карточки сущностей
- доменные ui/model части, которые переиспользуются в нескольких местах

Правило:
- если это не целый пользовательский сценарий, а одна предметная сущность, сначала смотри `entities/`

### `shared/`

Что здесь:
- базовые api-клиенты
- factories
- helpers
- общие типы
- общие ui primitives и shared molecules

Что искать здесь:
- API contracts
- typed responses
- общие search factories
- reusable helpers
- global shared UI

Правило:
- если логика используется в нескольких доменах или не принадлежит одной feature/entity, она обычно в `shared/`

## Как искать логику

Если ищешь:
- route страницы: смотри `pages/`, потом `pagesLayer/`
- page composition: смотри `pagesLayer/` и `widgets/`
- пользовательский сценарий: смотри `features/`
- доменный selector/card/local model: смотри `entities/`
- API, types, factories, helpers: смотри `shared/`

Практический порядок поиска:
1. найти route или экран
2. открыть `pagesLayer`
3. понять, какие `widgets/features/entities` участвуют
4. только потом идти глубже в `shared/`

## Где живет важная логика

### Search

Search это один из самых сложных доменов проекта.

Основные точки входа:
- `features/search/`
- `entities/search/`
- `shared/lib/factories/search.ts`
- `shared/model/api/search/`

Документация:
- [Search Docs](../features/search/README.md)
- [Tour Search Factory](../features/search/SEARCH_FACTORY.md)
- [Search Frontend Tech Debt](../features/search/SEARCH_FRONTEND_TECH_DEBT.md)
- [Search Backend Tech Debt](../features/search/SEARCH_BACKEND_TECH_DEBT.md)

Если задача связана с поиском:
- сначала читай search docs
- потом открывай `shared/lib/factories/search.ts`
- потом уже смотри конкретные `features/search/*` или `entities/search/*`

### API

Основные API contracts обычно лежат в:
- `shared/model/api/`
- `shared/model/types/`

Если поведение кажется странным:
- сначала проверь endpoint
- потом typed response
- потом model/factory, которая этот endpoint использует

### Forms and state

Основная orchestration-логика чаще всего находится не в React-компоненте, а в:
- `model.ts`
- `factory`
- Effector stores/events/effects

Если UI кажется “слишком тонким”, это нормально.

## Практические правила

- Не начинай разбор с UI-компонента, если задача похожа на data flow или state bug.
- Если поведение завязано на форму, ищи `effector-forms` model.
- Если поведение завязано на запросы и loading state, ищи `@farfetched/core` query/effect usage.
- Если модуль экспортирует `index.ts`, лучше идти через публичный API, а не через глубокий импорт.
- Если логика выглядит переиспользуемой, сначала проверь, нет ли уже решения в `shared/`.

## Что здесь не описано

Этот файл не дублирует:
- общий [README.md](../../README.md)
- search-specific документацию
- tech debt документы

Он нужен только как архитектурная навигация верхнего уровня.

## Связанные документы

- [Project Overview](./OVERVIEW.md)
- [Docs Index](../README.md)
- [Search Docs](../features/search/README.md)
