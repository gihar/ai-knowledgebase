---
title: Stanford CS329A — Self-Improving AI Agents
created: 2026-11-16
updated: 2026-11-16
type: entity
tags: [agent, training, reasoning, planning, eval, ai-engineering]
sources: [raw/articles/stanford-cs329a-forwarded-2026-11-16.md, raw/articles/stanford-cs329a-syllabus-2026-11-16.md, raw/articles/dair-harness-engineering-excerpt-2026-11-16.md]
confidence: high
---

# Stanford CS329A — Self-Improving AI Agents

[CS329A](https://cs329a.stanford.edu/) — курс-семинар Стэнфорда осеннего семестра **2025 года** об агентах, которые улучшаются через взаимодействие со средой, обратную связь и проверку результатов. Преподаватели, указанные в [официальной программе](../raw/articles/stanford-cs329a-syllabus-2026-11-16.md): Aakanksha Chowdhery и Azalia Mirhoseini. Курс включает чтение научных работ и исследовательский проект, а не обещает, что агент сам по себе станет умнее от просмотра лекций. ^[raw/articles/stanford-cs329a-syllabus-2026-11-16.md]

## Темы и последовательность

- Масштабирование вычислений во время решения задачи (*test-time compute*) и надёжная проверка ответов.
- Обучение на обратной связи от инструментов и кода; многошаговое рассуждение и [[agent-looping|планирование агентных циклов]].
- Масштабирование обучения с подкреплением, открытая эволюция агентных систем, поиск и исследовательские агенты.
- [[agentic-coding-workflows|Агенты разработки ПО]], память, оценка долгосрочных задач и робототехника. По каждой лекции официальный [учебный план](https://cs329a.stanford.edu/) перечисляет темы и рекомендованные статьи. ^[raw/articles/stanford-cs329a-syllabus-2026-11-16.md]

## Где смотреть и читать

1. [Официальная программа курса](https://cs329a.stanford.edu/) — учебный план, темы и список статей для чтения. [Локальный снимок](../raw/articles/stanford-cs329a-syllabus-2026-11-16.md).
2. [Плейлист Stanford Online на YouTube](https://www.youtube.com/playlist?list=PLangBM27OtEA) — записи лекций. В пересланном [скриншоте](../raw/articles/stanford-cs329a-forwarded-2026-11-16.md) показаны девять видео; это снимок плейлиста, а не число всех занятий курса.
3. [DAIR.AI Academy: Harness Engineering](https://academy.dair.ai/papers/collections/harness-engineering?view=latest) — отдельная обновляемая подборка работ об agent loops, контексте, инструментах, памяти, оркестрации, проверке и оптимизации агентного окружения. **Не является официальным списком литературы CS329A и шире темы самоулучшения**. [Снимок начала страницы](../raw/articles/dair-harness-engineering-excerpt-2026-11-16.md). ^[raw/articles/dair-harness-engineering-excerpt-2026-11-16.md]

## Практический смысл и оговорки

Для [[ai-engineering|проектирования агентных систем]] полезно отдельно измерять улучшение базовой модели (обучение/донастройка) и улучшение агентной обвязки (память, поиск, инструменты, проверки, контур выполнения). Результат агентного цикла не следует считать самообучением модели без изменения её параметров или явного механизма накопления опыта. Плейлист может охватывать лишь часть программы; дата и состав динамической коллекции DAIR.AI меняются. Статус записи на платную программу Stanford Online нужно проверять отдельно от открытого доступа к учебному плану и лекциям.

## Связанные страницы

- [[agent-looping]]
- [[agentic-coding-workflows]]
- [[ai-engineering]]
