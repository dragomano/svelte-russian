---
title: Поддержка браузеров
origin: https://svelte.dev/docs/svelte/browser-support
sidebar:
  order: 3
---

Таблица ниже показывает минимальные версии браузеров, в которых Svelte должен работать. Эти требования получены на основе API браузеров, которые используются во внутреннем коде Svelte.

| Браузер | Минимальная версия |
| - | - |
| Chrome/Edge | 96 |
| Firefox | 95 |
| Firefox (Android) | 94 |
| Safari | 15.2 |
| Opera | 82 |
| Opera (Android) | 67 |
| Samsung Internet | 17.0 |
| Android WebView | 96 |
| Internet Explorer | не поддерживается |

:::note
Это соответствует цели <a href="https://web-platform-dx.github.io/baseline/">Baseline</a> 2021 года.
:::

Эта таблица охватывает только сам Svelte. Она не включает [SvelteKit](/kit/getting-started/introduction/), другие библиотеки Svelte или ваш собственный код.

## Исключения

Некоторые функции Svelte требуют более высокой минимальной версии браузера. Вам следует учитывать следующую таблицу только в том случае, если вы используете эти конкретные функции.

| Функция | Chrome/Edge | Firefox | Safari |
| - | - | - | - |
| [`$state.snapshot`](/runes/state/#statesnapshot) | 98 | <span style="color: var(--sk-fg-4)">—</span> | 15.4 |
| [`bind:devicePixelContentBoxSize`](/template-syntax/bind/#размеры) | <span style="color: var(--sk-fg-4)">—</span> | <span style="color: var(--sk-fg-4)">—</span> | не поддерживается |
| [`flip` из `svelte/animate`](https://svelte.dev/docs/svelte/svelte-animate#flip) | <span style="color: var(--sk-fg-4)">—</span> | 126 | <span style="color: var(--sk-fg-4)">—</span> |

## Поддержка старых браузеров

Старые браузеры (например, встроенные в смарт-ТВ) официально не поддерживаются, но, как правило, всё заработает с помощью полифиллов и ручной доработки.

Попробуйте добавить [`@vitejs/plugin-legacy`](https://npmx.dev/package/@vitejs/plugin-legacy) в конфигурацию Vite, добавив полифиллы для более новых DOM API ([`after`](https://developer.mozilla.org/en-US/docs/Web/API/Element/after), [`append`](https://developer.mozilla.org/en-US/docs/Web/API/Element/append), [`before`](https://developer.mozilla.org/en-US/docs/Web/API/Element/before), [`prepend`](https://developer.mozilla.org/en-US/docs/Web/API/Element/prepend), [`remove`](https://developer.mozilla.org/en-US/docs/Web/API/Element/remove), [`replaceWith`](https://developer.mozilla.org/en-US/docs/Web/API/Element/replaceWith)) и `globalThis.customElements ??= undefined` перед импортом ваших Svelte-компонентов.
