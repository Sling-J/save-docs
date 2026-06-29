# Project Overview

## Что это за проект

`kaztour-frontend-react` это frontend на `Next.js 14` для продукта Kaztour.

Основной стек:
- `Next.js` Pages Router
- `React 18`
- `TypeScript`
- `Effector`
- `@farfetched/core`
- `effector-forms`
- `Tailwind CSS`
- `MUI`

## Быстрый старт

Основные команды:
- `npm run dev`
- `npm run build`
- `npm run start`
- `npm run fix:eslint`
- `npm run test`

Корневой [README.md](../../README.md) оставлен как GitLab-entrypoint и источник общей стартовой информации.

## Структура проекта

Основные директории:
- `pages/` - route entrypoints
- `pagesLayer/` - реализации страниц
- `widgets/` - крупные композиционные блоки
- `features/` - пользовательские сценарии
- `entities/` - доменные сущности
- `shared/` - переиспользуемый код, api, utils, types, ui
- `public/` - статические файлы
- `styles/` - глобальные стили

Рабочее правило импортов:
- `pages/pagesLayer -> widgets -> features -> entities -> shared`

## Ключевые документы

- общий docs index: [docs/README.md](../README.md)
- архитектурная карта: [docs/project/ARCHITECTURE.md](./ARCHITECTURE.md)
- search docs: [docs/features/search/README.md](../features/search/README.md)

Поиск туров это одна из ключевых и самых сложных частей проекта, поэтому документация по нему вынесена отдельно.
