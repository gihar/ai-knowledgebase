---
title: Claude Animation Skills
created: 2026-11-30
updated: 2026-11-30
type: entity
tags: [agent, workflow, automation, devtools, open-source]
sources: [raw/articles/claude-animation-skills-forwarded-2026-11-30.md, raw/articles/claude-animation-skills-readme-2026-11-30.md]
confidence: high
---

# Claude Animation Skills

Сторонний набор для [[claude-code]] от Артёма Новицкого. Из текстовой идеи агент составляет описание сцены, подготавливает код и запускает локальный рендер. Это не встроенная видеогенерация в чате Claude: короткие сцены собираются из шаблонов, а для полноценных объясняющих роликов отдельно готовятся сценарий, озвучка и кадры.

## Что входит

В [дереве репозитория на 30.11.2026](https://github.com/artemnovitckii/claude-animation-skills/tree/86f70106c9aeae1334184467da5776c533ada3bc/skills) — **11 каталогов с `SKILL.md`, но не 11 разных движков**: `/zach-3d-films` и `/zach-d-films` используют один движок.

- **Данные и схемы:** `/graph` — линейный график; `/map-route` — трёхмерная карта с маршрутом; `/breakdown` — разнесённый на детали 3D-объект с подписями.
- **Стили:** `/low-poly` — низкополигональное 3D; `/minecraft` — воксельная сцена; `/kurzgesagt` — плоская векторная анимация; `/minimalistic-graphics` и `/dan-koe` — чёрно-белая линейная графика.
- **Объясняющие ролики:** `/stick-figure` — стикмены; `/zach-d-films` (также `/zach-3d-films`) — 3D-мультфильм. Этот путь включает работу с текстом озвучки и синхронизацию подписей, а не только один запуск шаблона.

## Рендер и установка

- **Быстрые скиллы:** JSON → HTML-шаблон с GSAP или three.js → HyperFrames → вертикальный MP4 (1080×1920, 30 fps) и лист кадров с разметкой безопасной зоны Instagram. У двух объясняющих форматов собственные движки; HyperFrames не описан как универсальный рендерер для всего набора.
- **Требования по README:** macOS или Linux, FFmpeg, Node.js 18+, Python 3.9+. Для локальной озвучки и таймингов автор описывает отдельную установку `./install.sh --voice` (около 1 ГБ моделей).
- **Плагин:** манифест `animation-skills` версии `1.1.0`. Команды выполняются внутри Claude Code; при установке как плагина команды получают префикс, например `/animation-skills:graph`. Сквозное тестирование автор заявляет для варианта `git clone` + `./install.sh`, а не для плагина.

```text
/plugin marketplace add artemnovitckii/claude-animation-skills
/plugin install animation-skills@claude-animation-skills
```

Это вариант для короткой программной анимации без съёмки; другие подходы — в [[ai-motion-design]], а для обучающих видео о конкретной кодовой базе см. [[repo2video]]. Установка и рендер не проверялись. Рекламный блок про покупку аккаунта и его скриншот сохранены только как часть пересланного сообщения; они не являются требованиями проекта или рекомендацией.

## Материалы

- [Пересланное сообщение со скриншотом](../raw/articles/claude-animation-skills-forwarded-2026-11-30.md)
- [Снимок README](../raw/articles/claude-animation-skills-readme-2026-11-30.md) · [Манифест](https://github.com/artemnovitckii/claude-animation-skills/blob/86f70106c9aeae1334184467da5776c533ada3bc/.claude-plugin/plugin.json)
