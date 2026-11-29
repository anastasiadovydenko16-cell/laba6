# Anastasia Dovydenko — IT Sales · сайт-визитка

Концепция: **Pipeline Editorial** — страница выстроена как путь сделки по воронке
(Lead → Discovery → Qualification → Proposal → Closed-won).

## Структура
- `index.html` — главная
- `achievements.html` — страница «Мои достижения»
- `assets/css/achievements.css` — стили страницы «Мои достижения»
- `assets/css/tokens.css` — дизайн-токены (цвет, шрифты, шкала, отступы, движение)
  Шрифты: 2 семейства, 5 начертаний — Inter Tight (400 / 500 / 700 + курсив 500) и JetBrains Mono (400).
- `assets/css/base.css` — сброс, сетка `.container` / `.grid-12`, утилита `[data-reveal]`
- `assets/css/components.css` — `.label`, `.btn` (+ `--wine/--ghost/--paper/--sm`), `.chip`, `.status`, `.dot`, `.section-head`, шапка, меню, toast
- `assets/css/home.css` — секции главной
- `assets/js/main.js` — независимые модули (каждый проверяет наличие своих элементов)

## Секция 03 — «Технологии, которыми я владею» (ЛР № 6, CSS Grid)
- `#skills` состоит из двух блоков: тёмная полоса `.tech` (9 карточек технологий + итоговая плитка)
  и светлый блок `.skills__extra` (Hard / Soft skills с фильтром по этапам сделки).
- `.tech-grid` — CSS Grid с `grid-template-columns` и `grid-template-areas`:
  4 колонки (≥1181px) → 3 (≤1180px) → 2 (≤960px) → 1 (≤600px). HubSpot и AI занимают по две ячейки.
- Каждая карточка — тоже grid (шапка / текст / этапы воронки), у широких карточек — колонка с иллюстрацией.

## Как добавить страницу
1. Скопировать `<head>` и `<header>` из `index.html`.
2. Подключить `tokens.css`, `base.css`, `components.css` + свой `page.css`.
3. Секции оформлять через `.section > .container > .section-head`.

## Запуск
Открыть `index.html` в браузере (сборка не нужна).
