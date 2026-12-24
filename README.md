# OpenCode Pro Stack

Кураторский каталог топовых **Skills** и **MCP** для [OpenCode](https://opencode.ai).

Агент работает как Senior Full-Stack и UI/UX через код — без сотен случайных skills и без генерации картинок.

---

## Зачем этот репозиторий

OpenCode подхватывает skills из папок с `SKILL.md` и MCP из конфига.
Skills слишком много, description пересекаются, агент путается.

Этот каталог — сжатый **pro-стек** из трёх слоёв:

| Слой | Роль |
|------|------|
| **CORE** | Инфраструктура: доки, GitHub, браузер, контекст |
| **CODER** | Процесс, архитектура, TypeScript, рефакторинг |
| **DESIGNER** | UI/UX в коде (не генерация картинок) |

---

## Как это работает в OpenCode

1. **Skill** — папка с `SKILL.md`. Сначала видны только `name` и `description`.
2. Пути:
   - проект: `.opencode/skills/<имя>/SKILL.md`
   - глобально: `~/.config/opencode/skills/<имя>/SKILL.md`
   - также: `.claude/skills/`, `.agents/skills/`
3. **MCP** — только через `opencode.json` или `opencode mcp add`. Не в папки skills.
4. Меньше похожих description — точнее выбор skill.

---

## Быстрый старт

1. Superpowers (OpenCode ≥ 2.0.4) — в `opencode.json`:

```json
{
  "plugins": ["superpowers@git+https://github.com/obra/superpowers.git"]
}
```

2. Базовый MCP:

```text
opencode mcp add playwright -- npx -y @playwright/mcp
```

3. Дизайн-слой:

```text
npx impeccable install
```

4. Перезапуск OpenCode → `Tell me about your superpowers`

**Порядок:** процесс + MCP → coder → designer. Не ставь всё сразу.

---

## 1. CORE

| Название | Репозиторий | Зачем |
|----------|-------------|--------|
| **Context7** | [upstash/context7](https://github.com/upstash/context7) | Актуальная документация API |
| **GitHub MCP** | [github/github-mcp-server](https://github.com/github/github-mcp-server) | Issues, PR, ветки, релизы |
| **Playwright MCP** | [microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp) | Браузер, сценарии, скриншоты |
| **Chrome DevTools MCP** | [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | DOM, Network, ошибки, перф |
| **Headroom** | [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | Сжатие контекста (опционально) |

> MCP не хранятся в `.opencode/skills/`.

---

## 2. CODER

| Название | Репозиторий | Приоритет |
|----------|-------------|-----------|
| **Superpowers** | [obra/superpowers](https://github.com/obra/superpowers) | Обязательно (plugin) |
| **Addy Osmani** | [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | Production, review, тесты |
| **Matt Pocock** | [mattpocock/skills](https://github.com/mattpocock/skills) | TypeScript (выборочно) |
| **Vercel Skills** | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | React и web guidelines |
| **Serena** | [oraios/serena](https://github.com/oraios/serena) | MCP, семантика кода |
| **Graphify** | [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | Граф проекта |
| **Ponytail** | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | Опционально |

---

## 3. DESIGNER

| Название | Репозиторий | Приоритет |
|----------|-------------|-----------|
| **UI UX Pro Max** | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | ★★★ |
| **Impeccable** | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | ★★★ |
| **Frontend Design** | [frontend-design](https://github.com/anthropics/skills/tree/main/skills/frontend-design) | ★★★ |
| **Taste Skill** | [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | Опционально |
| **Brand Guidelines** | [brand-guidelines](https://github.com/anthropics/skills/tree/main/skills/brand-guidelines) | Опционально |

**Минимум:** UI UX Pro Max + Impeccable + Frontend Design

```text
npx impeccable install
```

---

## UI-библиотеки

| Библиотека | Репозиторий |
|------------|-------------|
| shadcn/ui | [shadcn-ui/ui](https://github.com/shadcn-ui/ui) |
| Radix | [radix-ui/primitives](https://github.com/radix-ui/primitives) |
| Lucide | [lucide-icons/lucide](https://github.com/lucide-icons/lucide) |

---

## Структура

```text
.opencode/
  skills/
    graphify/
    ui-ux-pro-max/
    frontend-design/
    impeccable/
  commands/
opencode.json
```

---

## Порядок установки

| Шаг | Что ставить |
|-----|-------------|
| 1 | Superpowers + Context7 + GitHub MCP |
| 2 | Playwright (± Chrome DevTools) |
| 3 | Serena + Graphify |
| 4 | Coder skills выборочно |
| 5 | Designer: Pro Max → Impeccable → Frontend Design |
| 6 | Headroom / Taste / Brand / Ponytail по необходимости |

---

## Чеклист

- [ ] Skills видны в OpenCode
- [ ] Superpowers отвечает
- [ ] Impeccable работает
- [ ] Context7 отдаёт свежую доку
- [ ] Playwright открывает страницу
- [ ] Нет дублей description

---

## Все ссылки

```text
https://github.com/obra/superpowers
https://github.com/addyosmani/agent-skills
https://github.com/mattpocock/skills
https://github.com/vercel-labs/agent-skills
https://github.com/oraios/serena
https://github.com/Graphify-Labs/graphify
https://github.com/DietrichGebert/ponytail
https://github.com/nextlevelbuilder/ui-ux-pro-max-skill
https://github.com/pbakaus/impeccable
https://github.com/anthropics/skills
https://github.com/Leonxlnx/taste-skill
https://github.com/upstash/context7
https://github.com/github/github-mcp-server
https://github.com/microsoft/playwright-mcp
https://github.com/ChromeDevTools/chrome-devtools-mcp
https://github.com/headroomlabs-ai/headroom
```

Из `anthropics/skills` копируй только:

- `skills/frontend-design`
- `skills/brand-guidelines`

---
