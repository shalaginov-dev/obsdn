# Сравнение Cursor, Codex, Claude Code и OpenCode

## Коротко

- **Cursor** — визуальная AI IDE. Часто лучший первый шаг, если хочешь видеть файлы и изменения.
- **Codex** — coding-agent инструменты OpenAI для работы с проектом, CLI, review и делегированием.
- **Claude Code** — coding agent Anthropic с сильным терминальным/IDE workflow, rules, skills, hooks и subagents.
- **OpenCode** — open-source coding agent с гибкой конфигурацией провайдеров, агентов, MCP и permissions.

## Как выбрать

| Если задача такая... | Начни с... |
|---|---|
| Хочу визуально разобраться в проекте | Cursor |
| Хочу быстро проверить репозиторий и сделать review через CLI | Codex или Claude Code |
| Хочу собрать повторяемый терминальный процесс | Codex / Claude Code / OpenCode |
| Хочу выбирать модели/провайдеров гибко и управлять настройками | OpenCode |
| Хочу делегировать параллельные подзадачи | Сравни subagents в Cursor/Codex/Claude Code/OpenCode |
| Хочу быстро сделать одну маленькую правку | Любой доступный agent, но сначала Git и diff |

## Сравнивай весь комплект, не только кнопку «Agent»

- качество модели на твоих задачах;
- работа с проектным контекстом;
- project rules / AGENTS.md / skills;
- tool calling и MCP;
- права, sandbox и approvals;
- subagents;
- проверка diff и review;
- локальные/облачные данные;
- стоимость полного выполнения;
- поддержка Windows и твой привычный workflow.

## Честный тест

Выбери один и тот же небольшой кейс 1С. Каждому инструменту дай одинаковый контекст и одинаковую задачу. Сравни:

1. Нашёл ли он правильные объекты?
2. Не придумал ли метаданные?
3. Сначала ли исследовал, а потом изменял?
4. Показал ли diff?
5. Запустил ли доступные проверки?
6. Объяснил ли, что не смог проверить?
7. Сколько времени и денег потратил?

Победитель — тот, кто дал наиболее корректный и проверяемый результат в твоём сценарии, а не тот, у кого красивее лендинг.

## Источники

- Cursor Agent: https://cursor.com/help/ai-features/agent
- Codex CLI: https://developers.openai.com/codex/cli
- Claude Code: https://code.claude.com/docs/en/overview
- OpenCode: https://opencode.ai/docs
