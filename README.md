# OpenCode Pro Stack

> Кураторский каталог топовых **Skills** и **MCP** для [OpenCode](https://opencode.ai) — чтобы агент работал как Senior Full-Stack + UI/UX через код.

Не «ещё 200 skills». Только то, что реально усиливает процесс, код и дизайн интерфейсов.

---

## Зачем этот репозиторий

OpenCode умеет подхватывать skills из папок с `SKILL.md` и MCP-серверы из конфига.  
Проблема: skills много, description пересекаются, агент путается.

Этот каталог — **проверенный pro-стек** из трёх слоёв:

| Слой | Роль |
|------|------|
| **CORE** | Инфраструктура: доки, GitHub, браузер, контекст |
| **CODER** | Процесс, архитектура, TypeScript, рефакторинг |
| **DESIGNER** | UI/UX **в коде** (не генерация картинок) |

---

## Как это работает в OpenCode

1. **Skill** = папка с `SKILL.md`. Агенту сначала видны `name` + `description`. Полный текст — по задаче.
2. Пути: `.opencode/skills/<имя>/` · `~/.config/opencode/skills/<имя>/` · также `.claude/skills/`, `.agents/skills/`
3. **MCP** — только через `opencode.json` / `opencode mcp add`, не в папки skills.
4. Меньше пересекающихся description → лучше выбор skill.

---

# Superpowers (OpenCode ≥ 2.0.4) — в opencode.json:
Порядок: процесс + MCP → coder → designer. Не ставь всё сразу.

1. CORE
| Название |	Репо |	Зачем |
|------|------|------|
| Context7 |	upstash/context7 |	Актуальные доки API |

---

GitHub MCP	github/github-mcp-server	Issues, PR, ветки
Playwright MCP	microsoft/playwright-mcp	Браузер, тесты UI
Chrome DevTools MCP	ChromeDevTools/chrome-devtools-mcp	DOM, Network, перф
Headroom (опц.)	headroomlabs-ai/headroom	Сжатие контекста
2. CODER
Название	Репо	Приоритет
Superpowers	obra/superpowers	Обязательно (plugin)
Addy Osmani	addyosmani/agent-skills	Production / review
Matt Pocock	mattpocock/skills	TypeScript (выборочно)
Vercel Skills	vercel-labs/agent-skills	React / web guidelines
Serena	oraios/serena	MCP, семантика кода
Graphify	Graphify-Labs/graphify	Граф проекта
Ponytail	DietrichGebert/ponytail	Опционально
3. DESIGNER
Название	Репо	Приоритет
UI UX Pro Max	nextlevelbuilder/ui-ux-pro-max-skill	★★★
Impeccable	pbakaus/impeccable	★★★ npx impeccable install
Frontend Design	anthropics/…/frontend-design	★★★
Taste Skill	Leonxlnx/taste-skill	опционально
Brand Guidelines	anthropics/…/brand-guidelines	опционально
Минимум Designer: Pro Max + Impeccable + Frontend Design.

Структура
text
.opencode/skills/   # плоские папки с SKILL.md
opencode.json       # plugins + mcp.servers
Порядок установки
Superpowers + Context7 + GitHub
Playwright (± DevTools)
Serena + Graphify
Coder skills выборочно
Designer: Pro Max → Impeccable → Frontend Design
Headroom / Taste / Brand / Ponytail — по необходимости
# "plugins": ["superpowers@git+https://github.com/obra/superpowers.git"]

opencode mcp add playwright -- npx -y @playwright/mcp
npx impeccable install
# перезапуск OpenCode → «tell me about your superpowers»
