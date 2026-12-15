# Wiki Log

> Chronological record of all wiki actions. Append-only.
> Format: `## [YYYY-MM-DD] action | subject`
> Actions: ingest, update, query, lint, create, archive, delete
> When this file exceeds 500 entries, rotate: rename to `log-YYYY.md`, start fresh.

## [2026-07-28] ingest | Open Minis mobile AI agent
- Captured forwarded post as `raw/articles/open-minis-mobile-ai-agent-2026-07-28.md`.
- Created `entities/open-minis.md` with caveats: GitHub link, license, architecture, privacy and device-permission details require separate verification.
- Updated `index.md`.

## [2026-06-02] create | Wiki initialized
- Domain: AI knowledge base — AI/ML, LLMs, agents, AI engineering, evals, safety, tools, companies, and practical implementation patterns.
- Structure created with SCHEMA.md, index.md, log.md, raw/, entities/, concepts/, comparisons/, queries/, _meta/.
- Path: /home/user/ai-knowledgebase

## [2026-06-02] ingest | Reveal.js for maintainable AI-generated presentations
- Captured forwarded post as `raw/articles/revealjs-maintainable-ai-generated-presentations-2026-06-02.md`.
- Copied image asset to `raw/assets/revealjs-readme-screenshot-2026-06-02.jpg` if available.
- Created `concepts/code-based-presentations.md`.
- Created `entities/revealjs.md`.
- Created `concepts/ai-engineering.md`.
- Updated `index.md`.

## [2026-06-02] ingest | OpenAI Codex Python SDK forwarded post
- Captured forwarded post as `raw/articles/openai-codex-python-sdk-2026-06-02.md`.
- Copied screenshot asset to `raw/assets/openai-codex-python-sdk-example-2026-06-02.jpg` if available.
- Created `entities/openai-codex-python-sdk.md`.
- Created `concepts/agentic-coding-workflows.md`.
- Updated `concepts/ai-engineering.md` with embedded coding-agent pattern.
- Updated `index.md`.

## [2026-06-02] update | Russian article content rule
- Проверены текущие wiki-страницы и описания в `index.md` на соответствие правилу русского контента.
- Переведены содержательные описания в `entities/`, `concepts/` и `index.md` на русский язык с сохранением имен технологий, команд, кода и wiki-ссылок.
- Переведены служебные подписи в `raw/articles/`; исходный текст постов и код сохранены, `sha256` пересчитан по обновленному телу файлов.

## [2026-06-02] update | Image embeds in raw articles
- Добавлено правило: изображения источников сохраняются в `raw/assets/` и вставляются в `raw/articles/` через Markdown image embed.
- В `raw/articles/openai-codex-python-sdk-2026-06-02.md` вставлена картинка `../assets/openai-codex-python-sdk-example-2026-06-02.jpg`.
- В `raw/articles/revealjs-maintainable-ai-generated-presentations-2026-06-02.md` вставлена картинка `../assets/revealjs-readme-screenshot-2026-06-02.jpg`.
- `sha256` обоих raw-файлов пересчитан по обновленному телу.

## [2026-06-02] update | Git synchronization rule
- Added SCHEMA.md rule: always run `git pull --ff-only` before any work with the base.
- Added SCHEMA.md rule: after changes, commit and `git push` to `origin/main`.


## [2026-06-02] ingest | llm-checker local LLM recommendations
- Captured forwarded post as `raw/articles/llm-checker-local-llm-recommendations-2026-06-02.md`.
- Copied screenshot asset to `raw/assets/llm-checker-recommend-coding-screenshot-2026-06-02.jpg`.
- Created `entities/llm-checker.md`.
- Created `concepts/local-llm-hardware-fit.md`.
- Updated `concepts/ai-engineering.md` with local-model hardware fit pattern.
- Updated `index.md`.

## [2026-06-02] ingest | Agent abstraction levels and token costs
- Captured forwarded post as `raw/articles/agent-abstraction-levels-token-costs-2026-06-02.md`.
- Copied screenshot asset to `raw/assets/agent-abstraction-levels-token-costs-2026-06-02.jpg`.
- Created `concepts/agent-abstraction-levels.md`.
- Updated `concepts/ai-engineering.md` with the agent-level scaling pattern.
- Updated `concepts/agentic-coding-workflows.md` with a link to agent abstraction levels.
- Updated `index.md`.


## [2026-06-03] ingest | OpenCode AI coding agent
- Captured conversation answer as `raw/articles/opencode-ai-coding-agent-2026-06-03.md`.
- Created `entities/opencode.md`.
- Updated `concepts/agentic-coding-workflows.md` with CLI/TUI coding agent pattern.
- Updated `concepts/ai-engineering.md` with OpenCode as developer workflow tooling.
- Updated `index.md`.


## [2026-06-03] ingest | Anthropic ant CLI for Claude Platform
- Captured forwarded post as `raw/articles/anthropic-ant-cli-claude-platform-2026-06-03.md`.
- Copied screenshot asset to `raw/assets/ant-cli-auth-login-2026-06-03.jpg`.
- Created `entities/ant-cli.md`.
- Updated `concepts/agentic-coding-workflows.md` with API-first CLI / Managed Agents pattern.
- Updated `concepts/ai-engineering.md` with Claude Platform CLI bridge pattern.
- Updated `index.md`.

## [2026-06-05] ingest | OpenCode rules and agents config
- Captured Telegram note as `raw/articles/opencode-rules-agents-config-2026-06-05.md`.
- Updated `entities/opencode.md` with AGENTS.md, `opencode.json`, custom agents, prompt-file and Claude fallback notes.
- Updated `concepts/agentic-coding-workflows.md` with project rules as part of the agent workflow.
- Updated `concepts/ai-engineering.md` with reproducible coding-agent instruction artifacts.
- Updated `index.md`.

## [2026-06-05] ingest | AI agent orchestration vs execution
- Captured Telegram post as `raw/articles/ai-agent-orchestration-vs-execution-2026-06-05.md`.
- Copied attached image to `raw/assets/ai-agent-orchestration-vs-execution-2026-06-05.jpg`.
- Created `concepts/ai-agent-orchestration.md`.
- Updated `concepts/agentic-coding-workflows.md` with orchestrator/executor role split.
- Updated `concepts/ai-engineering.md` with orchestration as work-cycle closure.
- Updated `concepts/agent-abstraction-levels.md` with orchestration tax notes.
- Updated `index.md`.

## [2026-06-09] ingest | Agent looping: single-agent, fleet, open and closed loops
- Captured Telegram post as `raw/articles/agent-looping-open-closed-fleet-2026-06-09.md`.
- Copied two attached images to `raw/assets/peter-steinberger-agent-looping-tweet-2026-06-09.jpg` and `raw/assets/agent-looping-single-fleet-open-closed-2026-06-09.jpg`.
- Created `concepts/agent-looping.md`.
- Updated `concepts/ai-agent-orchestration.md` with fleet looping notes.
- Updated `concepts/agentic-coding-workflows.md` with closed/open loop notes for coding agents.
- Updated `concepts/agent-abstraction-levels.md` with agent looping as a goal/workflow bridge.
- Updated `concepts/ai-engineering.md` with loop design as reusable process engineering.
- Updated `index.md`.

## [2026-06-09] ingest | Claude Code Dynamic Workflows
- Captured Telegram post as `raw/articles/claude-code-dynamic-workflows-2026-06-09.md`.
- Copied attached comparison image to `raw/assets/claude-code-dynamic-workflows-comparison-2026-06-09.jpg`.
- Created `entities/claude-code.md`.
- Created `concepts/dynamic-workflows.md`.
- Updated `concepts/agent-looping.md` with script-driven workflow notes.
- Updated `concepts/agentic-coding-workflows.md` with Claude Code Dynamic Workflows notes.
- Updated `concepts/agent-abstraction-levels.md` with workflows as coded orchestration.
- Updated `concepts/ai-engineering.md` with dynamic workflows as reusable pipeline artifacts.
- Updated `index.md`.

## [2026-06-09] ingest | Claude Code Dynamic Workflows official docs details
- Captured answer with official documentation findings as `raw/articles/claude-code-dynamic-workflows-official-docs-2026-06-09.md`.
- Updated `concepts/dynamic-workflows.md` with v2.1.154+, `/deep-research`, `ultracode`, `/workflows`, save locations, args, runtime limits, resume and permission notes.
- Updated `entities/claude-code.md` with official availability and practical implications.
- Updated `index.md`.

## [2026-06-13] ingest | Claude Duet vs Cowork sandbox comparison
- Captured Telegram image as `raw/articles/claude-duet-vs-cowork-sandbox-2026-06-13.md`.
- Copied attached comparison image to `raw/assets/claude-duet-vs-cowork-comparison-2026-06-13.jpg`.
- Created `comparisons/claude-duet-vs-cowork.md`.
- Updated `entities/claude-code.md` with Duet/Cowork access-boundary notes.
- Updated `concepts/agentic-coding-workflows.md` with sandbox-first execution notes.
- Updated `index.md`.

## [2026-06-14] ingest | Fish Speech local Russian voice cloning
- Captured Telegram note as `raw/articles/fish-speech-local-russian-voice-cloning-2026-06-14.md`.
- Created `entities/fish-speech.md`.
- Created `concepts/ai-video-dubbing.md`.
- Updated `concepts/agentic-coding-workflows.md` with media-pipeline skill notes.
- Updated `concepts/ai-engineering.md` with local TTS/voice-cloning workflow notes.
- Updated `index.md`.

## [2026-06-14] ingest | Codex goal mode measurable goals
- Captured web article as `raw/articles/codex-goal-mode-measurable-goals-2026-06-14.md`.
- Created `concepts/codex-goal-mode.md`.
- Updated `concepts/agent-looping.md` with Codex `/goal` as a single-agent loop example.
- Updated `concepts/agentic-coding-workflows.md` with measurable goal and Markdown state notes.
- Updated `concepts/ai-engineering.md` with goal mode as workflow artifact framing.
- Updated `index.md`.

## [2026-06-20] ingest | Zvec local embedded vector search
- Captured Telegram note as `raw/articles/zvec-local-embedded-vector-search-2026-06-20.md`.
- Created `entities/zvec.md`.
- Created `concepts/local-vector-search.md`.
- Updated `concepts/ai-engineering.md` with embedded vector search as an infrastructure pattern.
- Updated `index.md`.

## [2026-06-20] ingest | Datalab Lift document structured extraction
- Captured Telegram note and attached video as `raw/articles/datalab-lift-document-structured-extraction-2026-06-20.md`.
- Saved video and extracted frames under `raw/assets/`.
- Created `entities/lift.md`.
- Created `concepts/document-structured-extraction.md`.
- Updated `concepts/ai-engineering.md` with schema-first document extraction as a workflow pattern.
- Updated `index.md`.

## [2026-06-26] ingest | CopilotKit frontend stack for AI agents
- Раскрыт материал из X-поста `https://x.com/ataiiam/status/2069797329809395978` до статьи CopilotKit `https://www.copilotkit.ai/blog/frontend-stack-for-ai-agents`.
- Добавлен русский перевод как `raw/articles/copilotkit-frontend-stack-for-ai-agents-2026-05-20.md`.
- Created `entities/copilotkit.md`.
- Created `concepts/agentic-frontend-stack.md`.
- Updated `concepts/ai-engineering.md` with agentic frontend stack as an interface/protocol engineering artifact.
- Updated `index.md`.

## [2026-07-06] ingest | awesome-free-llm-apis free LLM API directory
- Captured forwarded Telegram note as `raw/articles/awesome-free-llm-apis-directory-2026-07-06.md`.
- Verified likely GitHub repository `amardeeplakshkar/awesome-free-llm-apis`; recorded GitHub API metadata and caveat that the social-post claim of 25k stars did not match API result at ingest time.
- Created `entities/awesome-free-llm-apis.md`.
- Created `concepts/free-llm-api-directories.md`.
- Updated `index.md`.

## [2026-08-05] query | Неуспешные cron-задачи Hermes
- Создано: `raw/articles/hermes-cron-failures-2026-08-05.md` — локальный снимок шести неуспешных запусков, основанный на статусах и журналах Hermes Cron.
- Создано: `queries/hermes-cron-failures-2026-08-05.md` — разделены реальные пропуски результатов и задачи, для которых корректным результатом был `[SILENT]`.
- Зафиксирована общая причина: неудачное обновление токена Codex; определён приоритет восстановления.
- Обновлён `index.md`.

## [2026-08-18] ingest | Skills for AI agents
- Сохранена статья vc.ru как `raw/articles/vc-skills-for-ai-agents-2026-08-18.md`; SHA256 тела зафиксирован во frontmatter.
- Создана концепт-страница `concepts/agent-skills.md` о формате `SKILL.md`, проектировании, безопасности и границе между скиллом, MCP и workflow.
- Обновлены `concepts/agent-abstraction-levels.md` и `concepts/ai-engineering.md`.
- Обновлён `index.md`.

## [2026-08-21] create | Triage тикетов в GitHub
- Создана концепт-страница `concepts/github-issue-triage.md` с переводами и практическим значением `triage` в GitHub Issues.
- Обновлён `index.md`.

## [2026-08-21] ingest | Готовые скиллы для AI-агентов
- Сохранён пересланный список как `raw/articles/ready-agent-skills-list-2026-08-21.md`.
- Изображение сохранено в `raw/assets/ready-agent-skills-list-2026-08-21.jpg`; SHA256 тела raw-статьи зафиксирован во frontmatter.
- Обновлена концепт-страница `concepts/agent-skills.md` с каталогом категорий и предупреждением о необходимости проверки скиллов перед установкой.
- Обновлён `index.md`.

## [2026-08-27] ingest | Screenshot to Code
- Сохранён официальный README репозитория `https://github.com/abi/screenshot-to-code` как `raw/articles/screenshot-to-code-2026-08-27.md`; SHA256 тела зафиксирован во frontmatter.
- Создана страница сущности `entities/screenshot-to-code.md` с описанием, поддерживаемыми стеками и примером промпта.
- Обновлена `concepts/ai-engineering.md` с паттерном генерации frontend-кода из скриншота.
- Обновлён `index.md`.

## [2026-08-27] update | Screenshot to Code forwarded demo
- Сохранено пересланное описание и промпт как `raw/articles/screenshot-to-code-forwarded-2026-08-27.md`; прикреплённая видеодемонстрация сохранена в `raw/assets/screenshot-to-code-demo-2026-08-27.mp4`.
- Обновлена `entities/screenshot-to-code.md`: добавлены сценарий для вайбкодинга, восстановление взаимодействий/анимаций по записи экрана и уточнённый промпт для Codex/Claude Code.
- Обновлён `index.md`.

## [2026-08-29] ingest | Обновлённый каталог готовых скиллов для AI-агентов
- Сохранена пересланная подборка из 27 скиллов как `raw/articles/ready-agent-skills-catalog-2026-08-29.md`; SHA256 тела зафиксирован во frontmatter.
- Прикреплённое изображение сохранено в `raw/assets/ready-agent-skills-catalog-2026-08-29.jpg`.
- Обновлена `concepts/agent-skills.md`: добавлен Prompt Master, выделены категории наглядности/медиа, разработки/данных и рабочего места.
- Обновлён `index.md`.

## [2026-10-11] ingest | repo2video для видеопояснения кода
- Сохранён README репозитория как `raw/articles/repo2video-readme-2026-10-11.md` с SHA256 тела.
- Создана `entities/repo2video.md` с ссылкой на скилл, назначением, зависимостями и ограничениями проверки.
- Обновлены `concepts/agent-skills.md` и `index.md`.

## [2026-10-11] ingest | 15 GitHub-репозиториев для AI-моушн-дизайна
- Сохранён пересланный пост со всеми 15 ссылками в `raw/articles/motion-design-15-repos-forwarded-2026-10-11.md`, изображение — в `raw/assets/motion-design-15-repos-2026-10-11.jpg`; SHA256 тела указан во frontmatter.
- Создана концепт-страница `concepts/ai-motion-design.md` с классификацией задач и оговорками; проверена доступность 15 ссылок на GitHub.
- Обновлены `concepts/agent-skills.md`, `entities/repo2video.md` и `index.md`.

## [2026-10-13] ingest | Turn Inspector для Claude Code
- Сохранён пересланный пост в `raw/articles/turn-inspector-forwarded-2026-10-13.md`, видео — в `raw/assets/turn-inspector-demo-2026-10-13.mp4`; SHA256 тела зафиксирован во frontmatter.
- Создана `entities/turn-inspector.md` с ссылкой на страницу разработчика, возможностями и различием между измеренным общим usage и оценками отдельных блоков.
- Обновлены `entities/claude-code.md` и `index.md`.

## [2026-10-20] ingest | Аудит вайб-кодинг приложения перед платежом
- Сохранены предоставленные пользователем 23 пункта и полный промпт для пяти субагентов в `raw/articles/vibe-coding-prepayment-checklist-2026-10-20.md`; SHA256 тела зафиксирован во frontmatter.
- Создана `concepts/vibe-coding-prepayment-audit.md` с группировкой и ограничениями по неподтверждённым сервисным утверждениям.
- Обновлены `concepts/agentic-coding-workflows.md`, `concepts/ai-engineering.md` и `index.md`.

## [2026-10-22] ingest | Claude Duet и тест первого пользовательского пути
- Два пересланных материала сохранены раздельно: `raw/articles/claude-duet-forwarded-2026-10-22.md` и `raw/articles/first-users-agent-qa-forwarded-2026-10-22.md`, включая полный промпт; SHA256 тела зафиксированы.
- Приложенные видео и схема сохранены в `raw/assets/`; созданы `entities/claude-duet-agent.md` и `concepts/first-user-agent-qa.md`.
- Проверены ключевые сведения об ограничениях Claude Duet по страницам Anthropic; разделены одноимённые режим разработки из старой схемы и новое облачное приложение.
- Обновлены `concepts/ai-agent-orchestration.md`, `concepts/vibe-coding-prepayment-audit.md`, `comparisons/claude-duet-vs-cowork.md` и `index.md`.

## [2026-10-25] ingest | Agent Skills и руководство по созданию скиллов
- Полное пользовательское сообщение, шесть правил и промпт для Claude Code сохранены без исполнения в `raw/articles/agent-skills-linux-foundation-best-practices-forwarded-2026-10-25.md`; SHA256 тела указан во frontmatter.
- Обновлена `concepts/agent-skills.md`: сверены сообщение Anthropic, руководство и спецификация; уточнено различие запуска продукта в октябре 2025-го и публикации стандарта в декабре 2025-го.
- Обновлён `index.md`.

## [2026-10-31] ingest | Пять дизайн-скиллов для AI-агентов
- Сохранены README Impeccable, Taste Skill, unslop, Hallmark и AI Design Skills по фиксированным коммитам в `raw/articles/*-readme-2026-10-31.md`; SHA256 тела каждого из пяти исходников проверен.
- Создана `concepts/ai-frontend-design-skills.md`: различия между аудитом, редизайном и созданием нового UI, требования к браузерной проверке, зависимости, лицензии и оговорки о непроверенной работе на реальном приложении.
- Обновлены `concepts/agent-skills.md` и `index.md`; проверены 38 страниц, wikilinks новой страницы и разрешённые теги.

## [2026-06-03] lint | Полная проверка базы
- Проверены: целостность wikilinks, минимум исходящих ссылок, теги по таксономии, sha256 raw-исходников, image embeds, синхронизация index.md и log.md.
- PASS: 5/5 wikilinks резолвятся; все страницы имеют ≥2 ссылки; все теги из таксономии; sha256 двух ingest-исходников совпадают; все referenced image-ассеты на месте.
- FAIL: `raw/articles/Ollama 0.24 ... .md` — не-ingest-orphan: имя файла нарушает соглашение (пробелы/заглавные/спецсимволы), frontmatter формата clippings вместо `source_url/ingested/sha256`, отсутствует в `index.md` и в логе ingest, нет wiki-страницы.
- WARN: `index.md` шапка устарела (дата 2026-06-02, раздел «Источники» не содержит 3-й raw-исходник); `log.md` ссылается на старый путь `/home/user/ai-knowledgebase`.

## [2026-06-03] ingest | Ollama 0.24 с поддержкой OpenAI Codex App
- Нормализован orphan-исходник: переименован в `raw/articles/ollama-0.24-codex-app-2026-06-03.md` (lowercase-hyphen), старый файл с пробелами/спецсимволами удален.
- Frontmatter приведен к raw/-схеме: `source_url` (gmail-клиппинг), `ingested: 2026-06-03`, `sha256` посчитан по телу — тело источника сохранено без изменений.
- Создан `entities/openai-codex-app.md` (confidence low).
- Создан `entities/ollama.md` (confidence low; имена/версии моделей помечены как непроверенные цитаты).
- Обновлен `index.md`: добавлены две сущности и raw-исходник, шапка → 2026-06-03, всего страниц 5 → 7.

## [2026-11-04] ingest | serejaris/cyber security skills
- Сохранён README по фиксированному коммиту `76e214a` в `raw/articles/cyber-security-skills-readme-2026-11-04.md`; SHA256 тела проверен.
- Создана `entities/cyber-security-skills.md` с каталогом девяти скиллов и границами разрешённого применения; установка и запуск не выполнялись.
- Обновлены `concepts/agent-skills.md` и `index.md`.

## [2026-11-10] ingest | Astryx от Meta
- Сохранены пересланное сообщение в `raw/articles/astryx-forwarded-2026-11-10.md`, видеодемонстрация в `raw/assets/astryx-demo-2026-11-10.mp4` и официальный README по фиксированному коммиту `8bc7850` в `raw/articles/astryx-readme-2026-11-10.md`; SHA256 тел источников зафиксированы.
- Создана `entities/astryx.md`: указаны бета-статус, назначение для людей и coding-агентов и расхождение «170+» в сообщении против «150+» в README.
- Обновлены `concepts/agentic-frontend-stack.md` и `index.md`.

## [2026-11-14] ingest | OpenAI Apps SDK UI
- Сохранены пересланное сообщение в `raw/articles/openai-apps-sdk-ui-forwarded-2026-11-14.md` и README OpenAI по фиксированному коммиту `0f00143` в `raw/articles/openai-apps-sdk-ui-readme-2026-11-14.md`; хеши тел источников зафиксированы.
- Создана `entities/openai-apps-sdk-ui.md` с границей между UI-библиотекой и полным Apps SDK, зависимостями и оговоркой о непроверенных названиях отдельных компонентов.
- Обновлены `concepts/agentic-frontend-stack.md` и `index.md`.

## [2026-11-16] ingest | Stanford CS329A Self-Improving AI Agents
- Сохранены пересланный текст и скриншот плейлиста в `raw/articles/stanford-cs329a-forwarded-2026-11-16.md` и `raw/assets/stanford-cs329a-playlist-2026-11-16.jpg`.
- Сохранены официальный учебный план Stanford и фрагмент динамической коллекции DAIR.AI в `raw/articles/`; SHA256 тел зафиксированы.
- Создана `entities/stanford-cs329a.md`; уточнено, что плейлист является частью программы, а подборка DAIR.AI — отдельный ресурс.
- Обновлены `concepts/agent-looping.md` и `index.md`.

## [2026-11-28] ingest | FFF — поиск по репозиторию для AI-агентов
- Сохранены README по коммиту `eb58401` в `raw/articles/fff-readme-2026-11-28.md` и график в `raw/assets/fff-benchmark-2026-11-28.png`; записан SHA256 тела.
- Создана `entities/fff.md`: инструменты MCP, отличие от разовых CLI-вызовов, границы авторского теста и различие `main` и стабильного релиза.
- Обновлены `entities/opencode.md`, `concepts/agentic-coding-workflows.md` и `index.md`.

## [2026-11-30] ingest | Claude Animation Skills — короткие ролики из кода
- Сохранены пересланное сообщение с рекламным скриншотом и README по коммиту `86f7010` с двумя иллюстрациями и лицензией.
- Создана `entities/claude-animation-skills.md`: проверены 11 каталогов скиллов и манифест плагина, разделены быстрый рендер через HyperFrames и объясняющие ролики с собственными движками. Установка и рендер не запускались.
- Обновлены `entities/claude-code.md`, `concepts/ai-motion-design.md` и `index.md`.

## [2026-12-02] ingest | A Visual Guide to Agent Harnesses
- Сохранены пересланная заметка и карточка статьи со ссылками на схемы. Полный текст и 37 иллюстраций сохранены локально вне публикации.
- Добавлено сравнение `comparisons/agent-harnesses.md` с акцентом на архитектуре Pi и оговоркой о версиях.
- Обновлены индекс и связи со страницами OpenCode и Agent looping.

## [2026-12-05] ingest | Post Quantum Cryptography Check
- Сохранены пересланное описание и карточка первоисточника по коммиту `7a8005e`; зафиксированы SHA256 тел.
- Создана `entities/post-quantum-cryptography-check.md`: границы шкалы 0–4, различие публичного хоста и канала CDN → origin, оговорки к аналитике TLS. Скилл не устанавливался и не запускался.
- Обновлены индекс и связи со страницами Claude Code и cyber.

## [2026-12-12] ingest | Icon Design
- Добавлены обзор скилла, пересланная заметка и `SKILL.md` по коммиту `da41f91` с лицензией MIT.
- Видео просмотрено по кадрам и сохранено локально без перепубликации; в заметке оставлена ссылка на пост автора.
- Обновлены индекс и связи со страницами Claude Code и дизайн-скиллов.

## [2026-12-15] ingest | irodori-cpu — японский TTS без GPU
- Добавлены обзор, карточка README по коммиту `635b93f` и пересланная заметка. Видео сохранено локально, без перепубликации.
- Сверены режимы синтеза и условия замеров; установка и генерация не запускались. Обновлены индекс и связь с Fish Speech.
