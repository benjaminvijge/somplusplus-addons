# API v2 JavaScript Reference

This reference covers executable add-ons only. API v1 packages are declarative JSON and cannot use JavaScript. The runtime implementation is in `somplusplus-test/addons.js`; the sandbox API wrapper is in `somplusplus-test/addon-sandbox.js`.

## Runtime model

`main.js` is evaluated once in a manifest-declared MV3 sandbox. It is not an ES module: do not use `import` or `export`, and do not use top-level `await`. Wrap asynchronous startup in an async function or call an async IIFE. The code receives sandbox-scoped `api`, `document`, and `window`. The `document` and `window` are for the add-on sandbox—not the parent SOMtoday document.

```js
(async () => {
  api.log(`Running API ${api.addon.apiVersion}`);
  api.ui.registerTab({
    id: 'hello-panel',
    title: 'Hello',
    location: 'settings',
    async render({ root, document }) {
      const heading = document.createElement('h2');
      heading.textContent = 'Hello from my add-on';
      root.replaceChildren(heading);
    },
  });
})();
```

Most bridge calls return Promises. Use `await` and handle failures. `api.log(value)` sends diagnostic text to the host; do not log credentials, student data, or secrets.

## Permission summary

| API surface | `permissions: []` | `somtoday.full` |
|---|---:|---:|
| `api.addon`, `api.ui.registerTab`, `api.games.register/close`, sandbox DOM | Yes | Yes |
| `api.widgets.*` | Yes | Yes |
| `api.bux.*` | Yes | Yes |
| `api.storage.*` for this add-on's own prefix | Yes | Yes |
| `api.storage.*` for `sceState` | No | Yes |
| `api.dom.*`, `api.menu.*`, `api.styles.*`, `api.text.*`, `api.shortcuts.*`, `api.somtoday.fetch` | No | Yes |

The host repeats permission and input validation for every bridge request. Do not attempt to bypass those checks or assume that code running in the sandbox can directly access host APIs.

## `api.addon`

- `api.addon.apiVersion` — numeric value `2`.

## `api.ui.registerTab(definition)`

Registers an interactive sandbox-rendered tab. No elevated permission is required.

```js
api.ui.registerTab({
  id: 'planner',                 // /^[a-z][a-z0-9-]{1,29}$/
  title: 'Planner',              // required, max 40 characters
  location: 'settings',          // 'settings' (default) or 'navigation'
  async render({ root, api, document, window }) {
    // Render only inside the sandbox root.
    root.replaceChildren(document.createTextNode('Ready'));
  },
});
```

- At most 4 runtime tabs per add-on; an ID must be unique in the package/runtime.
- The current host does not render static manifest `tabs` for API v2 packages that have an `entrypoint`; register their UI through this method instead.
- `location: 'settings'` displays in Add-ons settings. `location: 'navigation'` registers a regular Somtoday navigation tab and opens the add-on view.
- `render` may be asynchronous. It receives a sandbox-owned root, `api`, sandbox `document`, and sandbox `window`.
- The host clears the sandbox root before rendering. Keep state in your closure or your own storage if it must survive a rerender.
- Registration is local to the sandbox and does not grant page access.

## `api.games.register(definition)` and `api.games.close()`

Registers a game card that runs in the sandbox. No `somtoday.full` permission is required for a standalone game.

```js
api.games.register({
  id: 'memory-match',            // /^[a-z][a-z0-9-]{1,29}$/
  title: 'Memory Match',         // non-empty, max 48
  description: 'Match the pairs.', // non-empty, max 180
  render({ root, api, document, window, game }) {
    const button = document.createElement('button');
    button.textContent = 'Close game';
    const handleClose = () => game.close();
    button.addEventListener('click', handleClose);
    root.replaceChildren(button);
    return () => button.removeEventListener('click', handleClose);
  },
});
```

- At most 8 games per add-on.
- `render` receives `{ root, api, document, window, game }`; `game.close()` closes the active game.
- A game may return a synchronous or asynchronous cleanup function. The runtime calls it when the game closes or another sandbox view replaces it. Make cleanup idempotent.
- `api.games.close()` closes the currently active game, when there is one.
- If the game has no need for the host bridge, use `permissions: []`.

## `api.widgets.register(definition)` / `api.widgets.unregister(id)`

Registers safe, text-only content for the Apps marketplace. No elevated permission is required. The user chooses whether to place the widget; the host renders its fields as text and does not execute widget HTML or JavaScript.

```js
await api.widgets.register({
  id: 'daily-brief',               // /^[a-z][a-z0-9-]{1,29}$/
  title: 'Daily brief',            // required, max 56
  description: 'One-line summary', // required, max 180
  content: 'Everything is up to date.', // optional, max 800
  icon: '☀️',                      // optional, max 4 characters
  url: 'https://example.org/',     // optional, absolute http(s), host must contain a dot
  actionLabel: 'Open',             // optional, max 32
});
await api.widgets.unregister('daily-brief');
```

Maximum 12 registered widgets per add-on. Re-registering the same ID updates the definition. A widget registration is runtime state; disabling/removing the add-on removes the registration. Do not include private or sensitive data in widget text or links.

## `api.bux.*` — virtual test-game rewards

This is a local test feature, not real currency, payments, accounts, or a secure reward ledger. The methods do not require `somtoday.full`.

### `await api.bux.registerOffer(offer)`

Register after registering the corresponding game.

```js
await api.bux.registerOffer({
  id: 'memory-stars',
  gameId: 'memory-match',
  name: 'Memory Stars',
  description: 'Virtual coins for the demo game.',
  price: 25,             // integer 1–100000 test points
  amount: 100,           // integer 1–1000000 virtual reward units
  rewardLabel: 'Stars',  // optional, max 40
});
```

The game ID must belong to a game registered by this add-on. At most 12 offers per add-on.

### `await api.bux.pending()`

May be called while this add-on's game is open. Returns matching, unclaimed local test receipts:

```js
[{ id: 'receipt-id', offerId: 'memory-stars', amount: 100, rewardLabel: 'Stars' }]
```

### `await api.bux.acknowledge(receiptId)`

Acknowledge a pending receipt only after applying it to the game's own state. Returns `{ acknowledged: boolean }`, sometimes including `alreadyAcknowledged: true`. Persist processed receipt IDs in the add-on's own storage so reloading does not grant a reward twice. These receipts are not tamper-proof.

## `api.storage.get(keys)`, `.set(values)`, `.remove(keys)`

All add-ons have a private namespace: `sceAddonData:<addon-id>:<your-key>`. Use an explicit key such as `sceAddonData:my-addon:settings`.

```js
const key = 'sceAddonData:my-addon:settings';
const result = await api.storage.get(key);       // { [key]: value }
await api.storage.set({ [key]: { theme: 'dark' } });
await api.storage.remove(key);                   // removal must name keys
```

- With `permissions: []`, only keys beginning with the current add-on's exact namespace are accessible.
- With `somtoday.full`, the add-on may additionally read/write the `sceState` key. It still cannot access arbitrary extension storage or another add-on's namespace.
- The JSON-serialized value in a `set` request is limited to 512 KiB. Store only data required by the add-on, validate it when reading, and version your own stored schema.
- `get()` without explicit keys is rejected for a no-permission add-on; always pass your own key.

## `api.dom.*` — SOMtoday page bridge (requires `somtoday.full`)

Selectors and page data are powerful and can be fragile across SOMtoday releases. Use narrow selectors, check for missing results, and never assume the page structure is stable.

- `await api.dom.query(selector)` — returns up to 100 serialized matches. Each entry contains lowercase `tag`, `text` (max 4,000), `html` (max 8,000), optional `value` (max 2,000), and up to 40 attributes (values max 2,000).
- `await api.dom.setText(selector, text)` — sets text content on up to 100 matches; input text is truncated to 100,000 characters.
- `await api.dom.setHTML(selector, html)` — replaces inner HTML on up to 100 matches; HTML max 128 KiB. This can run arbitrary markup/script-like page content according to browser rules; only use on targets you own and trust.
- `await api.dom.insertHTML(selector, html, where)` — inserts up to 128 KiB at `beforebegin`, `afterbegin`, `beforeend`, or `afterend` (default `beforeend`).
- `await api.dom.remove(selector)` — removes up to 100 matches.
- `await api.dom.setAttribute(selector, name, value)` — sets an attribute; rejects empty names or names containing whitespace, angle brackets, quotes, or apostrophes.
- `await api.dom.setStyle(selector, property, value)` — sets a CSS property; property must be a normal CSS property name or custom property.
- `await api.dom.click(selector)` — clicks the first match; returns `{ clicked: boolean }`.
- `await api.dom.on(selector, eventName, callback)` — delegated capture listener; allowed events are `click`, `input`, `change`, `submit`, `keydown`. Resolves to a listener ID. Callback receives a serialized detail object (type, text, value, id, attributes), not the original DOM event.
- `await api.dom.off(listenerId)` — removes a listener created by `dom.on`.

Most mutation methods return `{ changed: count }`. Selector strings are limited to 500 characters. The API does not expose raw DOM nodes to the sandbox.

## `api.menu.registerItem(definition)` / `.unregisterItem(id)` (requires `somtoday.full`)

Adds a safe text action to the existing SOMtoday hamburger menu. Callback code executes in the add-on sandbox; no add-on HTML is inserted into the menu.

```js
await api.menu.registerItem({
  id: 'open-planner',
  title: 'Open planner', // max 48
  icon: '✦',             // optional, max 4 characters
  onClick: () => openPlanner(),
});
await api.menu.unregisterItem('open-planner');
```

At most 8 menu actions per add-on. Keep callback IDs unique. The menu item is removed on disable/remove; manual unregister is useful when the feature is no longer needed.

## `api.styles.install(id, css)` / `.remove(id)` (requires `somtoday.full`)

Installs CSS in the SOMtoday page, not in the isolated UI sandbox. Use a unique ID matching `^[a-z][a-z0-9-]{1,29}$`. At most 12 stylesheets; CSS must be non-empty and at most 64 KiB. The current validator rejects `@import`, URL sources, `expression()`, `javascript:`, `behavior:`, `-moz-binding`, backslashes/escapes, and a closing `</style` sequence. This is a restricted styling API, not a full CSS security sanitizer. Avoid external assets and selectors that affect unrelated page content.

```js
await api.styles.install('planner-theme', '.my-planner { color: #123; }');
await api.styles.remove('planner-theme');
```

Styles installed by an add-on are removed when the add-on runtime is stopped.

## `api.text.replace(selector, from, to)` (requires `somtoday.full`)

Replaces matching exact text-node content under selected page elements and reapplies the rule after page mutations. `selector`, `from`, and `to` are each limited to 500 characters. `from` must be non-empty. At most 50 rules per add-on.

```js
await api.text.replace('h1.page-title', 'Original heading', 'Updated heading');
```

This is not a general substring replace: matching is based on trimmed text-node equality. The runtime remembers original text and restores it on stop only if the node still contains the add-on's applied replacement. Avoid replacing labels that can contain user/student data.

## `api.shortcuts.register(definition)` / `.unregister(id)` (requires `somtoday.full`)

Registers a keyboard shortcut. At least one modifier (`ctrl`, `alt`, `shift`, or `meta`) is required. Allowed keys: letters/digits, F1–F12, Escape, Enter, Space, and arrow keys. The current runtime blocks common browser/editing combinations when Ctrl or Meta is used (including copy/paste/cut/select-all/undo/redo/tab/window/new/reload/address/search/save/print). Input, textarea, select, and contenteditable targets are ignored.

```js
await api.shortcuts.register({
  id: 'open-planner',
  key: 'j',
  ctrl: true,
  shift: true,
  onPress: () => openPlanner(),
});
await api.shortcuts.unregister('open-planner');
```

At most 24 shortcuts per add-on. Shortcuts are removed on stop. Avoid trapping keys users expect Somtoday or the browser to handle.

## `api.somtoday.fetch(url, options)` (requires `somtoday.full`)

Sends a credentialed request through the host bridge. Only HTTPS requests to the current SOMtoday host or a hostname ending in `.somtoday.nl` are accepted. Allowed methods are `GET`, `POST`, `PUT`, `PATCH`, and `DELETE`; default is `GET`. `GET` and `DELETE` omit the request body. Response text is capped at 200,000 characters and parsed as JSON when possible.

```js
const result = await api.somtoday.fetch('https://leerling.somtoday.nl/api/example', {
  method: 'GET',
  headers: { Accept: 'application/json' },
});
if (!result.ok) throw new Error(`SOMtoday returned ${result.status}`);
```

The user is logged in to SOMtoday; requests may read or change sensitive school records. Request only the minimum endpoint and method required, validate response data, and do not send it elsewhere. The bridge does not grant permission to arbitrary hosts.

## `api.log(message)`

Sends a diagnostic string to the host. The message is converted to text and truncated to 1,000 characters. Do not log credentials, tokens, student names, grades, or other personal information.

## API v2 anti-patterns

- Do not use `chrome.*`, browser extensions APIs, `parent.document`, or selectors that assume access to the SOMtoday page from `main.js`.
- Do not build a script loader, remote-code loader, eval wrapper, or a second network API.
- Do not put markup in `api.widgets` fields; they are plain text.
- Do not request `somtoday.full` only to get persistent state; use own namespaced storage.
- Do not assume bridge calls are synchronous.
- Do not assume runtime registration persists after disable, removal, or restart; register again at startup.
