---
title: GitHub Copilot CLI
origin: https://svelte.dev/docs/ai/copilot-plugin
sidebar:
  order: 3
---

Открытый [репозиторий](https://github.com/sveltejs/ai-tools) с кодом MCP-сервера также является [маркетплейсом плагинов](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/plugins-finding-installing) для GitHub Copilot CLI.

Маркетплейс позволяет установить плагин `svelte`, который предоставит локальный stdio MCP-сервер, [навыки](/ai/skills) для инструктирования LLM о том, как правильно писать код на Svelte 5, и специализированного агента для редактирования Svelte-файлов.

По возможности рекомендуем инструктировать LLM выполнять MCP-вызовы через агента (можно явно упомянуть агента в сообщении, чтобы делегировать ему работу) при создании или редактировании файлов `.svelte` или модулей `.svelte.ts`/`.svelte.js` — это поможет экономить контекст за счёт более эффективной обработки задач, специфичных для Svelte.

## Установка

В VS Code выполните команду «Install plugin from source» и укажите URL репозитория:

```text
https://github.com/sveltejs/ai-tools
```

Также можно добавить репозиторий как маркетплейс из Copilot CLI:

```bash
copilot plugin marketplace add sveltejs/ai-tools
```

Затем установите плагин Svelte:

```bash
copilot plugin install svelte@ai-tools
```

Те же команды можно выполнить из интерактивной сессии Copilot CLI:

```bash
/plugin marketplace add sveltejs/ai-tools
/plugin install svelte@ai-tools
```
