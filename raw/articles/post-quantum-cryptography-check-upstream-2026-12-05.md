---
source_url: https://raw.githubusercontent.com/davila7/claude-code-templates/7a8005e0e4c8fb06a59aa4995a021ae6426c1be6/cli-tool/components/skills/security/post-quantum-cryptography-check/SKILL.md
ingested: 2026-12-05
sha256: 8554346bf3c238dbfce0b5a7d559ba03ec6710e29da5349262bd0ab2588cf4c5
---
# Post Quantum Cryptography Check — карточка первоисточника

- [SKILL.md по коммиту `7a8005e`](https://raw.githubusercontent.com/davila7/claude-code-templates/7a8005e0e4c8fb06a59aa4995a021ae6426c1be6/cli-tool/components/skills/security/post-quantum-cryptography-check/SKILL.md)
- [Карточка Claude Code Templates](https://www.aitmpl.com/component/skills/security/post-quantum-cryptography-check)
- [Уточнения правил оценки в PR #1867](https://github.com/davila7/claude-code-templates/pull/1867)
- SHA256 оригинального `SKILL.md`: `3940953f7fde3324ce6c5e32ca2aadb42f901ef6a5a07cf0ff5a9a0ab044bd46`.

По документации: навык предназначен для проверки конфигурации публичных хостов проекта в режиме чтения. Кандидатов ищет в файлах проекта, а список должен подтвердить пользователь. Скрипту нужен Python 3.9+ без сторонних пакетов; проверка делает сетевые запросы, а аналитика Cloudflare требует отдельного токена на чтение. Оценка 0–4 относится к набору проверок инструмента, а не к безопасности проекта в целом.
