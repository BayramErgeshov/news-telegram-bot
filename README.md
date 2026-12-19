# Sber Bank News Digest Bot

Автоматический дайджест банковских новостей: собирает RSS-ленты банковской/финансовой прессы, отфильтровывает релевантные для банка новости, делает краткую выжимку через LLM и рассылает готовый дайджест в Telegram-канал.

Сделан во время практики в одном из бакнов. Реализован как workflow в [n8n](https://n8n.io/) (визуальный no-code/low-code оркестратор), а не как отдельный сервис — весь пайплайн виден и воспроизводим из файла [`workflow.json`](workflow.json).

## Как это работает

```
Schedule Trigger (каждые 2 часа)
        │
        ├── Fetch Banki.ru RSS ──┐
        ├── Fetch RBK RSS ───────┼── Merge ── Parse RSS
        └──────────────────────┘                │
                                                 ▼
                                      Build Groq Prompt
                                                 │
                                                 ▼
                                 Filter Bank-Related News (по ключевым словам)
                                                 │
                                                 ▼
                                   Summarize via Groq LLM (llama-3.3-70b)
                                                 │
                                                 ▼
                                        Extract Summary
                                                 │
                                                 ▼
                                      Send to Telegram
```

1. **Schedule Trigger** — запускает пайплайн каждые 2 часа.
2. **Fetch Banki.ru RSS / Fetch RBK RSS** — забирают последние новости с `banki.ru` и RBC.
3. **Merge → Parse RSS** — парсят XML вручную (регулярками, без зависимостей) в список `{title, description, link, source}`.
4. **Filter Bank-Related News** — отсекает всё, что не касается банков/финансов, по списку ключевых слов (банк, кредит, ставка, ЦБ, рубль, инфляция, ипотека и т.д.). Если релевантных новостей нет — пайплайн ничего не отправляет.
5. **Build Groq Prompt → Summarize via Groq LLM** — просит модель `llama-3.3-70b-versatile` (через Groq API, OpenAI-совместимый эндпоинт) сделать выжимку новости в 2-3 предложения на русском для сотрудников банка, с эмодзи по теме.
6. **Extract Summary → Send to Telegram** — отправляет готовое саммари в Telegram-канал через Bot API.

## Запуск

1. Импортировать [`workflow.json`](workflow.json) в свой n8n (Workflows → Import from File).
2. Заменить плейсхолдеры в нодах `Summarize via Groq LLM` и `Send to Telegram`:
   - `{{GROQ_API_KEY}}` — ключ с [console.groq.com](https://console.groq.com/)
   - `{{TELEGRAM_BOT_TOKEN}}` — токен бота от [@BotFather](https://t.me/BotFather)
   - `{{TELEGRAM_CHAT_ID}}` — id канала/чата, куда слать дайджест
3. Активировать workflow.

## Стек

- **n8n** — оркестрация пайплайна
- **RSS** (banki.ru, РБК) — источники новостей
- **Groq API** (llama-3.3-70b-versatile) — суммаризация на естественном языке
- **Telegram Bot API** — доставка готового дайджеста
