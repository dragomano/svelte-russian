---
title: Пользовательские рендереры
origin: https://svelte.dev/docs/svelte/custom-renderers
sidebar:
  order: 5
---

По умолчанию компоненты Svelte рендерятся в DOM. _Пользовательский рендерер_ позволяет им рендериться куда-то ещё — в сцену WebGL, в нативный мобильный интерфейс, в терминал, в PDF-документ — при этом вы продолжаете писать обычные компоненты Svelte с состоянием, пропсами, управляющими конструкциями и всем остальным, к чему привыкли.

Рендерер — небольшой объект, который сообщает Svelte, как создавать, располагать и обновлять узлы целевой среды. Всё остальное берёт на себя Svelte.

Эта возможность пока экспериментальна, поэтому её нужно подключить, добавив опцию `experimental.customRenderer` везде, где вы [настраиваете](https://svelte.dev/docs/kit/@sveltejs-kit-vite) Svelte, — обычно это `svelte.config.js` или `vite.config.js`:

```js ins="customRenderer: true"
// vite.config.js
import { defineConfig } from 'vite';
import { svelte } from '@sveltejs/vite-plugin-svelte';

export default defineConfig({
  plugins: [
    svelte({
      compilerOptions: {
        experimental: {
          customRenderer: true
        }
      }
    })
  ]
});
```

API может измениться до того, как экспериментальный флаг будет удалён.

## Выбор рендерера

Когда опция установлена в `true`, компоненты по-прежнему рендерятся в DOM, если не указано иное. Компонент выбирает рендерер с помощью [`<svelte:options>`](https://svelte.dev/docs/svelte/svelte-options), указывая на модуль, который его экспортирует:

```svelte
// Scene.svelte
<svelte:options customRenderer="three-renderer" />

<script>
  let { speed } = $props();
  let rotation = $state(0);
</script>

<mesh rotation={[0, rotation, 0]} onclick={() => (rotation += speed)}>
  <boxGeometry args={[1, 1, 1]} />
</mesh>
```

:::note
`three-renderer` — это вымышленный пакет, который используется в качестве примера на протяжении всей страницы.
:::

Элементы в компоненте с пользовательским рендерером — в нашем случае `<mesh>` и `<boxGeometry>` — не имеют для Svelte никакого особого значения. Svelte передаёт их имена и атрибуты рендереру, а тот решает, что с ними делать.

Путь к модулю разрешается так же, как любой другой импорт в компоненте, поэтому это может быть имя пакета, алиас или путь относительно компонента (`customRenderer="./renderer.js"`).

### Рендерер по умолчанию

Если большинство ваших компонентов используют один и тот же рендерер, вы можете сделать его рендерером по умолчанию, передав путь к модулю вместо `true`:

```js ins="customRenderer: 'three-renderer'"
// vite.config.js
import { defineConfig } from 'vite';
import { svelte } from '@sveltejs/vite-plugin-svelte';

export default defineConfig({
  plugins: [
    svelte({
      compilerOptions: {
        experimental: {
          customRenderer: 'three-renderer'
        }
      }
    })
  ]
});
```

Отдельные компоненты по-прежнему могут выбрать другой рендерер или вообще отказаться от пользовательского рендерера с помощью `<svelte:options customRenderer={null} />`.

Модуль рендерера по умолчанию импортируется каждым компонентом, поэтому глобально заданный путь не может быть относительным — он разрешался бы относительно каждого компонента, а не относительно вашего конфигурационного файла. Используйте имя пакета, импорт по подпути вроде `#lib/renderer.js` или абсолютный путь.

### Выбор рендерера по файлу

Для более тонкой настройки передайте функцию. Она получает имя файла каждого компонента и возвращает модуль рендерера для этого компонента или `null` для DOM:

```js {10-12}
// vite.config.js
import { defineConfig } from 'vite';
import { svelte } from '@sveltejs/vite-plugin-svelte';

export default defineConfig({
  plugins: [
    svelte({
      compilerOptions: {
        experimental: {
          customRenderer: ({ filename }) => {
            return filename.includes('/src/scene/') ? 'three-renderer' : null;
          }
        }
      }
    })
  ]
});
```

Поскольку функция знает, для какого файла выбирается рендерер, она может возвращать и путь относительно этого файла. `<svelte:options customRenderer={...}>` в компоненте имеет приоритет над функцией.

## Запуск вне браузера

Многие рендереры нацелены на среды, которые вообще не являются браузерами: на терминал, генератор PDF, нативную среду выполнения или тестовый раннер. В таких средах `svelte` обычно разрешается в серверную реализацию, которая рендерит компоненты в строки HTML вместо их запуска.

Чтобы использовать пользовательские рендереры там, добавьте [условие разрешения](https://nodejs.org/api/packages.html#conditional-exports) `svelte-custom-renderer` — тогда `svelte` будет разрешаться в реализацию, которая запускает компоненты. В Node запускайте код с флагом `--conditions=svelte-custom-renderer`. Если вы используете сборщик, добавьте `svelte-custom-renderer` в список его условий разрешения. Если условие отсутствует, Svelte выбросит ошибку с объяснением, что делать.

Ваши компоненты по-прежнему нужно компилировать, как и в любом приложении на Svelte, — например, собирая их с помощью Vite и `vite-plugin-svelte`.

Вот пример часов, которые работают в терминале:

```svelte
// Clock.svelte
<svelte:options customRenderer="terminal-renderer" />

<script>
  let time = $state(new Date());

  $effect(() => {
    const interval = setInterval(() => (time = new Date()), 1000);
    return () => clearInterval(interval);
  });
</script>

<box border="round" padding={1}>
  <text bold>Сейчас {time.toLocaleTimeString()}</text>
</box>
```

Чтобы запустить их, передайте рендерер в [`mount`](https://svelte.dev/docs/svelte/svelte#mount) вместе с целью, созданной этим рендерером:

```js
// main.js
import { mount } from 'svelte';
import renderer, { draw } from 'terminal-renderer';
import Clock from './Clock.svelte';

const screen = renderer.createFragment();

mount(Clock, {
  target: screen,
  renderer
});

// отрисовываем `screen` в терминале и каждый раз, когда он меняется
draw(screen);
```

:::note
Как и `three-renderer`, `terminal-renderer` — вымышленный пакет. Настоящий терминальный рендерер перерисовывал бы экран при каждом изменении со стороны Svelte, вызывая методы вроде `insert` и `setText`.
:::

Каждую секунду эффект обновляет `time`, Svelte обновляет текстовый узел через рендерер, а рендерер перерисовывает экран. Рендерер PDF работал бы так же, только вместо непрерывной отрисовки вы бы преобразовывали отрендеренное содержимое в PDF один раз — после того, как `mount` вернёт значение.

`props`, экспорты компонента и [`unmount`](https://svelte.dev/docs/svelte/svelte#unmount) работают так же, как и с DOM.

## Использование в браузере

В браузере вы можете использовать компонент с пользовательским рендерером внутри обычного приложения на Svelte, как и любой другой компонент, при условии, что его рендерер поддерживает использование внутри DOM. Большинство рендереров, рассчитанных на браузер, это поддерживают, но загляните в документацию рендерера; о том, как это работает, читайте в разделе [Смешивание рендереров](#смешивание-рендереров):

```svelte
// App.svelte
<script>
  import Scene from './Scene.svelte';
</script>

<h1>Моя сцена</h1>

<canvas width="800" height="600">
  <Scene speed={0.1} />
</canvas>
```

Приложение можно целиком отрендерить с помощью пользовательского рендерера, передав рендерер в [`mount`](https://svelte.dev/docs/svelte/svelte#mount) вместе с целью, созданной этим рендерером, — как в [примере с терминалом](#запуск-вне-браузера) выше:

```js
// main.js
import { mount } from 'svelte';
import renderer from 'three-renderer';
import Scene from './Scene.svelte';

const root = renderer.createFragment();

mount(Scene, {
  target: root,
  renderer,
  props: { speed: 0.1 }
});

// теперь `root` содержит узлы сцены
```

## Что поддерживается

Компоненты с пользовательским рендерером поддерживают большую часть Svelte, включая руны, пропсы, [сниппеты](/template-syntax/snippet/), компоненты, [контекст](/runtime/context/), блоки [`{#if}`](/template-syntax/if/), [`{#each}`](/template-syntax/each/), [`{#key}`](/template-syntax/key/) и [`{#await}`](/template-syntax/await/), [`<svelte:boundary>`](/special-elements/svelte-boundary/), [`<svelte:element>`](/special-elements/svelte-element/), [привязки](/template-syntax/attach/), [выражения `await`](/template-syntax/await-expressions/), `bind:` для компонентов и `bind:this` для элементов (это даёт вам узел элемента рендерера).

Атрибуты, включая `class`, `style`, `class:` и `style:`, передаются рендереру как атрибуты (см. [Написание рендерера](#написание-рендерера)). Атрибуты событий вроде `onclick` передаются в `addEventListener` рендерера.

Некоторые возможности имеют смысл только вместе с DOM и вызывают ошибку компиляции в компонентах с пользовательским рендерером:

- `bind:` для элементов, кроме `bind:this`
- [переходы](https://svelte.dev/docs/svelte/transition) (`transition:`, `in:` и `out:`) и [анимации](https://svelte.dev/docs/svelte/animate) (`animate:`)
- устаревшая директива [`on:`](https://svelte.dev/docs/svelte/legacy-on)
- [`{@html ...}`](/template-syntax/html/)
- [`<svelte:head>`](/special-elements/svelte-head/), [`<svelte:window>`](/special-elements/svelte-window/), [`<svelte:document>`](/special-elements/svelte-document/) и [`<svelte:body>`](/special-elements/svelte-body/)
- `<svelte:options css="injected" />`

### Стили

Svelte по-прежнему ограничивает стили компонента с пользовательским рендерером областью видимости, добавляя к применяемым элементам класс вроде `svelte-xyz123`, но не внедряет их в страницу — сможет ли ваш рендерер использовать CSS, зависит от самого рендерера.

Если в опциях компилятора задано `css: 'injected'` (а в некоторых конфигурациях это делается в режиме разработки), для компонентов с пользовательским рендерером эта опция игнорируется. Указание `<svelte:options css="injected" />` в компоненте с пользовательским рендерером — ошибка.

### Серверный рендеринг

Компоненты с пользовательским рендерером ничего не выводят во время серверного рендеринга. Если пользовательский рендерер используется в браузере, компоненты будут созданы уже там, после загрузки страницы. DOM вокруг них отрисовывается на сервере и гидратируется как обычно.

## Написание рендерера

Экспорт по умолчанию модуля рендерера — это объект, созданный с помощью `createRenderer` из `svelte/renderer`. Вот полноценный рендерер, который рендерит в обычные JavaScript-объекты, — хорошая отправная точка для экспериментов. Настоящий рендерер обращался бы напрямую к целевой платформе, создавая нативные представления, объекты сцены и тому подобное.

```js
// renderer.js
import { createRenderer } from 'svelte/renderer';

export default createRenderer({
  createFragment() {
    return { type: 'fragment', children: [], parent: null };
  },
  createElement(name) {
    return {
      type: 'element',
      name,
      attributes: {},
      listeners: {},
      children: [],
      parent: null
    };
  },
  createText(data) {
    return { type: 'text', data, parent: null };
  },
  createComment(data) {
    return { type: 'comment', data, parent: null };
  },

  getNodeType(node) {
    return node.type;
  },
  getText(node) {
    return node.data;
  },
  setText(node, text) {
    node.data = text;
  },

  getAttribute(element, name) {
    return element.attributes[name] ?? null;
  },
  setAttribute(element, name, value) {
    element.attributes[name] = value;
  },
  removeAttribute(element, name) {
    delete element.attributes[name];
  },
  hasAttribute(element, name) {
    return name in element.attributes;
  },

  getFirstChild(node) {
    return node.children[0] ?? null;
  },
  getLastChild(node) {
    return node.children.at(-1) ?? null;
  },
  getNextSibling(node) {
    const siblings = node.parent?.children ?? [];
    return siblings[siblings.indexOf(node) + 1] ?? null;
  },
  getParent(node) {
    return node.parent;
  },

  insert(parent, node, anchor) {
    // вставка фрагмента вставляет его дочерние узлы и оставляет фрагмент пустым
    const nodes = node.type === 'fragment' ? node.children.splice(0) : [node];

    // при необходимости удаляем узел из его текущего родителя
    for (const child of nodes) this.remove(child);

    const index = anchor ? parent.children.indexOf(anchor) : parent.children.length;
    parent.children.splice(index, 0, ...nodes);

    for (const child of nodes) child.parent = parent;
  },
  remove(node) {
    if (node.parent) {
      node.parent.children.splice(node.parent.children.indexOf(node), 1);
      node.parent = null;
    }
  },

  addEventListener(element, type, handler) {
    (element.listeners[type] ??= new Set()).add(handler);
  },
  removeEventListener(element, type, handler) {
    element.listeners[type]?.delete(handler);
  }
});
```

:::note
`createRenderer` возвращает свой аргумент без изменений — его цель в том, чтобы обеспечить типизацию.
:::

В следующих разделах описано, что Svelte ожидает от каждого метода.

### Узлы

Svelte работает с четырьмя видами узлов: фрагментами, элементами, текстовыми узлами и комментариями. Это могут быть любые объекты, которые подходят вашему рендереру.

- `createFragment()` создаёт фрагмент — временный контейнер для нескольких узлов. Когда фрагмент вставляется куда-либо, его дочерние узлы переносятся туда, а сам фрагмент остаётся пустым. Фрагменты также используются как цели монтирования
- `createElement(name)` создаёт элемент с указанным именем, например `'mesh'` (какие элементы доступны в вашей цели рендеринга, решаете вы)
- `createText(data)` создаёт текстовый узел
- `createComment(data)` создаёт комментарий. Svelte использует комментарии как невидимые метки, например чтобы запомнить, где должно находиться содержимое блока `{#if}`, поэтому отображать их не нужно
- `getNodeType(node)` возвращает `'fragment'`, `'element'`, `'text'` или `'comment'`
- `getText(node)` возвращает текст текстового узла или данные комментария
- `setText(node, text)` изменяет текст текстового узла

### Дерево

- `insert(parent, node, anchor)` вставляет `node` в `parent` перед `anchor` или в конец, если `anchor` равен `null`. Узел может уже находиться в дереве — в таком случае его нужно переместить
- `remove(node)` удаляет узел из его родителя
- `getParent(node)`, `getFirstChild(node)`, `getLastChild(node)` и `getNextSibling(node)` возвращают соответствующий узел или `null`

### Атрибуты

- `setAttribute(element, name, value)` вызывается для каждого атрибута, причём значение передаётся таким, каким оно есть в компоненте, — число, массив, объект, функция и так далее, — а не преобразуется в строку. Это включает атрибуты, которые в DOM являются свойствами, а не атрибутами, например `value` и `checked`. Как ваш рендерер будет их трактовать — как свойства, атрибуты или что-то ещё, — решаете вы
- `removeAttribute(element, name)` вызывается вместо `setAttribute`, когда значение равно `null` или `undefined`
- `getAttribute(element, name)` возвращает текущее значение или `null`, если атрибут не установлен
- `hasAttribute(element, name)` сообщает, установлен ли атрибут. Svelte использует именно этот метод, а не проверку того, возвращает ли `getAttribute` значение `null`, поэтому в вашем рендерере атрибут может быть установлен и при этом иметь значение `null`

`class` и `style` всегда передаются строками. Svelte объединяет атрибут `class` с директивами `class:` и локальным классом, а атрибут `style` — с директивами `style:`, и задаёт результат одним действием.

### События

- `addEventListener(element, type, handler, options)` вызывается для атрибутов событий вроде `onclick`, а `options` описывает, является ли обработчик перехватывающим (`onclickcapture`) или пассивным. Вызывайте `handler` при каждом событии — можно передавать ему любые аргументы, которые имеют смысл для вашего рендерера, и они будут переданы обработчику события в компоненте
- `removeEventListener(element, type, handler, options)` удаляет обработчик. Как и в DOM, Svelte не вызывает его при удалении элемента: предполагается, что элемент и его обработчики отбрасываются вместе

### Пересечения

`embed` и `host` необязательны и нужны только в том случае, если ваш рендерер будет использоваться вместе с DOM или с другими рендерерами. Они описаны [ниже](#смешивание-рендереров).

## TypeScript

Если вы пишете рендерер на TypeScript, передайте типы своих узлов в `createRenderer`, чтобы параметры каждого метода были типизированы:

```ts
import { createRenderer } from 'svelte/renderer';

export default createRenderer<{
  fragment: SceneFragment;
  element: SceneObject;
  text: SceneText;
  comment: SceneMarker;
}>({
  // ...
});
```

Если вы этого не сделаете, типы узлов будут выведены из возвращаемых типов `createFragment`, `createElement`, `createText` и `createComment`, при условии что эти методы идут первыми в объекте. Явная передача типов даёт более понятные сообщения об ошибках и работает в любом порядке.

Тип `Renderer` также экспортируется из `svelte/renderer` — для кода, который работает с рендерерами, например функции, оборачивающей один из них. Он принимает ту же запись типов узлов: `Renderer<{ fragment: ...; element: ...; text: ...; comment: ... }>`.

## Смешивание рендереров

Компоненты, использующие разные рендереры, можно вкладывать друг в друга, если заинтересованные рендереры это предусматривают. Страница может содержать 3D-сцену, а сцена, в свою очередь, — DOM-контент, например HTML-подписи, расположенные поверх 3D-объектов. Контекст, пропсы, сниппеты, [границы ошибок](/special-elements/svelte-boundary/) и реактивность работают через эту границу.

Если вы используете библиотеку рендереров, её документация должна рассказывать, где её компоненты можно применять. Остальная часть этого раздела — для авторов рендереров.

Место, где содержимое одного рендерера появляется внутри содержимого другого, называется _пересечением_. Внешний рендерер — это _хост_, внутренний — _гость_. Для каждого пересечения Svelte нужны две вещи:

- `container`, принадлежащий гостю, в который рендерится содержимое гостя
- опционально — `node`, принадлежащий хосту, который представляет содержимое гостя в дереве хоста. Если такого узла нет, Svelte вставляет пустой текстовый узел

Рендереры предоставляют их через два необязательных метода, `embed` и `host`:

- `embed` вызывается у гостя. Это означает «я знаю, как поместить своё содержимое внутрь дерева другого рендерера»
- `host` вызывается у хоста. Это означает «я знаю, как освободить место для содержимого другого рендерера внутри своего дерева»

Сначала Svelte пробует `embed` гостя, затем `host` хоста. Если нет ни того, ни другого, выбрасывается ошибка. У DOM нет ни одного из этих методов, поэтому в смешанном приложении их всегда предоставляет пользовательский рендерер:

| Ситуация                                          | Какой метод вызывается                                   | Пример                                  |
| ------------------------------------------------- | --------------------------------------------------------- | ---------------------------------------- |
| Содержимое пользовательского рендерера внутри DOM | `embed` пользовательского рендерера                      | сцена WebGL на обычной странице          |
| DOM-контент внутри пользовательского рендерера   | `host` пользовательского рендерера                       | HTML-подписи поверх 3D-сцены            |
| Содержимое рендерера A внутри рендерера B         | `embed` рендерера A, либо `host` рендерера B, если у A нет `embed` | рендерер графиков внутри нативного приложения |

Иными словами: реализуйте `embed`, если ваш рендерер будет использоваться внутри DOM-приложений, — а это случай большинства рендереров. Реализуйте `host`, если DOM-контент (или контент другого рендерера) должен иметь возможность появляться внутри дерева вашего рендерера.

### `embed`

`embed` получает рендерер `host` (`null` для DOM), а также `parent` и `anchor` позиции, в которую рендерится содержимое. Вот как рендерер canvas мог бы использовать его, чтобы рендерить в элемент `<canvas>`, написанный пользователем, или создать собственный canvas:

```js
export default createRenderer({
  // ...

  embed({ host, parent }) {
    if (host !== null) {
      throw new Error('Рендерер canvas можно использовать только внутри DOM');
    }

    const canvas = parent instanceof HTMLCanvasElement ? parent : document.createElement('canvas');
    const scene = create_scene(canvas);

    return {
      // вставляем canvas, только если создали его сами
      node: canvas === parent ? undefined : canvas,
      // корневой узел сцены, в который рендерится содержимое
      container: scene.root,
      // вызывается после удаления содержимого
      destroy: () => scene.dispose()
    };
  }
});
```

Как и в этом примере, выбросить ошибку — лучший способ отклонить позицию, которую ваш рендерер не поддерживает. Это также способ выразить такие требования, как «только внутри `<canvas>`».

### `host`

`host` — зеркальное отражение. Он получает рендерер `guest` (`null` для DOM) и возвращает `node` из вашего рендерера, который нужно поместить в ваше дерево, и `container`, принадлежащий гостю:

```js
export default createRenderer({
  // ...

  host({ guest }) {
    if (guest !== null) {
      throw new Error('Внутри сцены можно отрендерить только DOM-контент');
    }

    // объект сцены, который отображает DOM-элемент в виде наложения
    const overlay = create_overlay();

    return {
      node: overlay,
      container: overlay.element,
      destroy: () => overlay.dispose()
    };
  }
});
```

### Правила для пересечений

- `embed` и `host` вызываются один раз для каждого пересечения, синхронно, при создании компонента (или сниппета). Каждый экземпляр компонента получает собственный вызов
- `parent` может быть ещё не привязан ни к чему. Если компонент находится на верхнем уровне разметки своего родителя, `parent` — это фрагмент, который ещё не вставлен, поэтому не измеряйте вёрстку и не рассчитывайте, что страница подключена, внутри этих методов. Если компонент находится непосредственно внутри элемента, например `<canvas>` выше, `parent` — это сам элемент
- Svelte вставляет и удаляет `node` в дереве хоста, а также вставляет и удаляет содержимое в `container`. `destroy` вызывается после всего этого, поэтому используйте его только для освобождения собственных ресурсов — не удаляйте `node` или содержимое самостоятельно
- Несколько пересечений могут использовать один контейнер, например несколько сцен, отрисованных в один и тот же canvas. Svelte сохраняет их содержимое в том же порядке, что и их узлы в дереве хоста, в том числе когда они переставляются блоком `{#each}` с привязкой по ключам
- Обработчики DOM-событий вроде `onclick` работают внутри DOM-контейнера, даже если контейнер не является частью страницы. События не распространяются от одного рендерера к другому
- Сниппеты можно передавать между рендерерами, если они созданы компонентом, скомпилированным с `experimental.customRenderer`. Сниппеты, созданные с помощью [`createRawSnippet`](https://svelte.dev/docs/svelte/svelte#createRawSnippet), нельзя отрендерить пользовательским рендерером
