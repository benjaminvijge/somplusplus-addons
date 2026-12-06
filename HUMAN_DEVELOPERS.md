# Add-on Development Guide for People

This guide is for developers building packages by hand. It applies to the current Som++ Test add-on engine. Start with the API choice; it determines whether your package needs JavaScript and what the user must approve.

## 1. Choose an API version

- Choose **API v1** for static information. You write `addon.json` with one or more text/link tabs. There is no JavaScript, no permission prompt, no dynamic state, and no SOMtoday access.
- Choose **API v2 with `permissions: []`** for interactive UI, a game, a safe text widget, or private persistent data. JavaScript runs in an isolated sandbox; it still cannot directly read the SOMtoday page.
- Choose **API v2 with `permissions: ["somtoday.full"]`** only if you specifically need an approved bridge to SOMtoday's page, `sceState`, page styling/text, shortcuts, menu actions, or SOMtoday requests. This triggers an elevated warning.

Do not confuse `formatVersion: 1` with `apiVersion: 1`. The ZIP format is version 1 for both declarative and code packages. The API version selects the capability model.

## 2. Create a minimal API v1 add-on

Create a directory outside the Som++ source tree, for example:

```text
my-study-notes/
├── addon.json
└── README.md
```

`addon.json`:

```json
{
  "format": "sompp-addon",
  "formatVersion": 1,
  "apiVersion": 1,
  "id": "study-notes",
  "name": "Study Notes",
  "version": "1.0.0",
  "description": "A short set of study notes and official references.",
  "permissions": [],
  "tabs": [
    {
      "id": "notes",
      "title": "Notes",
      "location": "settings",
      "content": [
        { "type": "heading", "text": "Before you begin" },
        { "type": "paragraph", "text": "Write a concise, useful explanation here." },
        { "type": "notice", "text": "This declarative add-on cannot read your SOMtoday data." },
        { "type": "link", "text": "Official guide", "url": "https://example.org/guide" },
        { "type": "divider" }
      ]
    }
  ]
}
```

Use the complete field and length rules in [`FORMAT.md`](FORMAT.md). The UI renders text safely; it does not support HTML, CSS, buttons, inputs, or scripts. If you need interaction, move to API v2 rather than trying to smuggle code through text fields.

## 3. Create an API v2 add-on

Directory layout:

```text
my-interactive-addon/
├── addon.json
├── main.js
├── README.md                 optional
└── assets/                   optional; only declared images are allowed
    └── icon.png
```

Minimal API v2 manifest:

```json
{
  "format": "sompp-addon",
  "formatVersion": 1,
  "apiVersion": 2,
  "id": "focus-cards",
  "name": "Focus Cards",
  "version": "1.0.0",
  "description": "A tiny interactive focus card.",
  "permissions": [],
  "entrypoint": "main.js",
  "icon": "assets/icon.png"
}
```

Example `main.js` that registers an interactive settings tab:

```js
(() => {
  const storageKey = 'sceAddonData:focus-cards:state';

  api.ui.registerTab({
    id: 'focus',
    title: 'Focus',
    location: 'settings',
    async render({ root, api, document }) {
      const heading = document.createElement('h2');
      heading.textContent = 'Focus Cards';

      const output = document.createElement('p');
      const state = await api.storage.get(storageKey);
      output.textContent = state[storageKey]?.message || 'No saved message.';

      const input = document.createElement('input');
      input.maxLength = 100;
      input.setAttribute('aria-label', 'Message');
      const save = document.createElement('button');
      save.type = 'button';
      save.textContent = 'Save';
      save.addEventListener('click', async () => {
        const value = input.value.trim();
        await api.storage.set({ [storageKey]: { message: value } });
        output.textContent = value || 'No saved message.';
      });

      root.replaceChildren(heading, output, input, save);
    },
  });
})();
```

Important: `main.js` is not an ES module and is not compiled. Do not write `import`, `export`, or top-level `await`. For asynchronous initialization, use an async IIFE. The `document` and `window` supplied to your code belong to the sandbox page, not SOMtoday. Use only APIs documented in [`API_REFERENCE.md`](API_REFERENCE.md).

## 4. Ask for elevated permission only when necessary

If your add-on needs an API in the elevated list, update the manifest:

```json
"permissions": ["somtoday.full"]
```

Examples that require it include `api.dom.*`, `api.menu.*`, `api.styles.*`, `api.text.*`, `api.shortcuts.*`, access to `sceState`, and `api.somtoday.fetch`. Describe exactly why the feature needs each capability. The permission is not granular: it is powerful access to the Som++/SOMtoday bridge. Do not hide this fact in the name or description.

An add-on with no elevated permission can still use its own namespaced storage, register sandbox tabs/games, register safe Apps widgets, and use the virtual BUX test-game methods. See [`SECURITY.md`](SECURITY.md) before using page APIs.

## 5. Build the ZIP

The archive must put `addon.json` at the root:

```sh
cd my-study-notes
zip -r ../study-notes.zip addon.json README.md
```

For an image, include the declared path explicitly:

```sh
zip -r ../focus-cards.zip addon.json main.js README.md assets/icon.png
```

Avoid zipping the enclosing directory itself; that produces `my-study-notes/addon.json` and the installer will reject it. Keep the ZIP under 1 MiB and within every limit in [`FORMAT.md`](FORMAT.md). The current format has a 12-entry limit; skip optional directory entries if your ZIP tool adds them.

## 6. Test the package

1. Validate JSON syntax with a JSON editor or `python -m json.tool addon.json`.
2. Compare the manifest with [`addon.schema.json`](addon.schema.json) and the runtime rules in [`FORMAT.md`](FORMAT.md).
3. Inspect the archive listing and verify `addon.json` is at its root:

   ```sh
   unzip -l ../study-notes.zip
   unzip -p ../study-notes.zip addon.json
   ```

4. In Som++ Test, open **Settings → Add-ons**, upload the ZIP, inspect the preview and permission summary, and install it.
5. Test the first render, every button/link, empty state, malformed or missing stored data, and browser resize where relevant.
6. Disable and re-enable the add-on. Remove it and verify that the UI and registrations disappear.
7. Install an update using the same `id`; verify that existing user data remains compatible.
8. For a code add-on, read `main.js` as if it were untrusted. Check that it does not request unnecessary permissions, create unbounded timers/listeners, or expose student data.
9. Retest using the exact Som++ release build you plan to support. Som++ Test behavior is experimental and can change before 2.0.0.

The repository's add-on tests can be run from the project root with `npm run test:addons`. Use the test harness for package validation and lifecycle behavior; still exercise the final ZIP in a real extension installation because browser sandbox behavior is not completely covered by static tests.

## 7. Design and accessibility checklist

- Use a unique, stable add-on ID and a clear display name.
- Keep descriptions short and accurately describe data access.
- Use semantic headings, buttons, labels, and status text in interactive UI.
- Set `textContent` for user-provided text. Do not interpolate untrusted strings into HTML.
- Make buttons keyboard-operable and inputs labeled.
- Show a clear empty, loading, success, and error state where applicable.
- Keep storage minimal and validate it every time it is read.
- Do not store passwords, session tokens, or unnecessary student data.
- Remove listeners, intervals, observers, styles, and registrations when no longer needed.
- Keep widgets text-only and useful without exposing private data on the Apps page.
- Do not make claims that an add-on was reviewed, certified, or secure unless that process actually happened.

## 8. Source files in this repository

When diagnosing current behavior, inspect these implementation files rather than relying on a remembered API:

- `somplusplus-test/addons.js` — ZIP parsing, manifest validation, install/enable/remove lifecycle, host-side permission and payload validation, API bridge, add-on manager, tabs, menu items, games, and widgets.
- `somplusplus-test/addon-sandbox.html` and `addon-sandbox.js` — isolated sandbox page and JavaScript API wrapper.
- `somplusplus-test/manifest.json` — MV3 sandbox and extension resource configuration.
- `somplusplus-test/docs/addons/addon.schema.json` — JSON Schema companion.
- `tests/addons.mjs` — behavior and security regression tests.

Do not modify the release build while working on the Som++ Test developer docs or examples.
