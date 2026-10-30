## Основные режимы разрешений

* manual mode on - запрашивает каждый раз.
* accept edits on - всё ещё запрашивает.
* plan mode on - предлагает только план, реализует его только по подтверждению.
* auto mode on - старается не прерывать вопросами.

COCOJAMBOFAMILY5

| Задача в Rails                  | Основная модель | Альтернатива |
| ------------------------------- | --------------- | ------------ |
| 🏗️ **Проектирование системы**  | **Opus 5.5**    | Fable 5.1 (^) |
| 🧠 **Сложная реализация**       | **Opus 5.5**    | Sonnet 5.5 (\_) |
| 🔨 **Обычное программирование** | **Sonnet 5.5**  | Opus 5.5 (^) |
| 🩹 **Мелкая правка**            | **Sonnet 5.5**  | Haiku 4.5 (\_) |

## Claude Code → DeepSeek

Claude Code говорит на Anthropic Messages API; DeepSeek умеет его принимать через совместимый
endpoint — без прокси. Настройка в `~/.claude/settings.json`, блок `env` (получает только Claude
Code, не все процессы как `.bashrc`):

```json
"env": {
  "ANTHROPIC_BASE_URL": "https://api.deepseek.com/anthropic",
  "ANTHROPIC_AUTH_TOKEN": "sk-…",
  "ANTHROPIC_MODEL": "deepseek-v4-pro",
  "ANTHROPIC_DEFAULT_OPUS_MODEL": "deepseek-v4-pro",
  "ANTHROPIC_DEFAULT_SONNET_MODEL": "deepseek-v4-pro",
  "ANTHROPIC_DEFAULT_HAIKU_MODEL": "deepseek-flash",
  "ANTHROPIC_DEFAULT_FABLE_MODEL": "deepseek-v4-pro",
  "CLAUDE_CODE_SUBAGENT_MODEL": "deepseek-flash",
  "CLAUDE_CODE_EFFORT_LEVEL": "max",
  "CLAUDE_CODE_AUTO_COMPACT_WINDOW": "786432"
}
```

`DEFAULT_*_MODEL` перемапливают алиасы (opus/sonnet/haiku/fable) на модели DeepSeek.
Проверка: `env -i HOME=$HOME PATH=$PATH claude -p "…"` — ответила ⇒ конфиг подхвачен.
`[claude-code:unrecognized_model]` в логе — норма.

⚠ URL и имена моделей гниют (актуально на 2026-10: `deepseek-v4-pro`, `deepseek-flash`).
Диагностика: 401 = токен, model-not-found = имя модели, 404/connection = URL.
`/anthropic/v1/models` не реализован (404) — списка моделей нет, проверять пингом
`curl -s https://api.deepseek.com/anthropic/v1/messages`.
