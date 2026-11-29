---
title: Pi
origin: https://svelte.dev/docs/ai/pi-plugin
sidebar:
  order: 5
---

[Pi](https://pi.dev) поддерживает [пакеты](https://pi.dev/docs/packages), объединяющие расширения и навыки. У Svelte есть пакет для Pi, опубликованный под именем `@sveltejs/pi`.

## Установка

В Pi 0.99.0 или новее установите пакет из командной строки:

```sh
pi install npm:@sveltejs/pi
```

Добавьте `-l`, чтобы установить его только для текущего проекта.

Вот и всё! Теперь у вас настроены Svelte [MCP-сервер](/ai/mcp/overview/), [навыки](/ai/skills) и [инструкции](/ai/instructions).

Если вы уже настроили MCP-сервер Svelte в `mcp.json`, пакет использует существующую конфигурацию вместо регистрации новой.

:::note
В отличие от остальных плагинов, пакет Pi не включает субагента `svelte-file-editor` ([субагенты](/ai/subagents)), так как Pi сознательно не поставляется с субагентами. Если вы хотите делегировать работу изолированному контексту, попросите Pi запустить ещё один экземпляр себя (например, командой `pi --print "<задача>"`). Запущенный экземпляр также загружает установленные вами пакеты, поэтому у него по-прежнему будут доступны MCP-сервер Svelte, навыки и инструкции.
:::

## Настройка

По умолчанию MCP-сервер, навыки и инструкции включены. Вы можете настроить MCP-сервер и инструкции, создав файл `svelte.json`:

- локально, в `.pi/svelte.json` (читается только в доверенных проектах)
- глобально, в `~/.pi/agent/svelte.json`

```json
{
  "$schema": "https://svelte.dev/pi/schema.json",
  "mcp": {
    "type": "local", // или "remote"; по умолчанию local
    "enabled": true,
    "exposure": "direct" // или "codemode", "deferred", "hidden"; по умолчанию direct
  },
  "instructions": {
    "enabled": true
  }
}
```

После изменения конфигурации выполните `/reload`.

### Навыки

Навыками управляет сам Pi: вы можете включать и отключать каждый из них командой `pi config` (или `pi config --local` для текущего проекта) либо отфильтровать их в вашем `settings.json` для Pi:

```json
{
  "packages": [
    {
      "source": "npm:@sveltejs/pi",
      "skills": ["skills/svelte-code-writer"] // или [], чтобы отключить все
    }
  ]
}
```

Подробнее — в разделе [Pi package filtering](https://pi.dev/docs/latest/packages#select-package-resources).
