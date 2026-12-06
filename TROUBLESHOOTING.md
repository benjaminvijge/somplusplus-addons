# Add-on Troubleshooting

## “`addon.json` must be at the root of the ZIP”

The archive contains a parent directory, such as `my-addon/addon.json`. Create the ZIP from inside the source folder, naming its files directly:

```sh
cd my-addon
zip -r ../my-addon.zip addon.json README.md main.js
```

## “This is not a supported package” or “Unsupported API version”

Check exact spelling and numeric values:

```json
"format": "sompp-addon",
"formatVersion": 1,
"apiVersion": 1
```

`formatVersion` and `apiVersion` are different concepts. Current supported API values are 1 and 2.

## “API v1 does not allow code or permissions”

API v1 is declarative JSON only. Remove `entrypoint`, `main.js`, and permission requests; or move the package to API v2, add `entrypoint: "main.js"`, include a real `main.js`, and explicitly declare `permissions: []` or the necessary `somtoday.full` permission.

## “API v2 requires entrypoint main.js” / missing code

Set `"entrypoint": "main.js"`, include a non-empty `main.js` at the ZIP root, and make sure `apiVersion` is numeric `2`. Do not put it inside a nested folder.

## “Unknown fields” in manifest, tab, or block

The runtime rejects fields it does not know. Remove typos, comments, trailing commas, and invented properties. JSON has no comments. Use only the fields and block types listed in [`FORMAT.md`](FORMAT.md).

## Declarative tab is missing

Check that API v1 has 1–4 tabs, each with a valid unique ID, a non-empty title, and a content array. API v1 needs a tab. A static link must be HTTPS. No block can exceed the documented 500-character text limit.

For API v2 tabs, verify that `main.js` calls `api.ui.registerTab()` at startup, uses a valid ID and non-empty title, and does not throw before registration. Runtime code can register up to four dynamic tabs.

## Link or image is rejected

- Declarative links must use an absolute `https://` URL.
- Widget links may use `http://` or `https://` and must have a valid hostname.
- Images must be PNG, JPG/JPEG, or WebP inside `assets/` and declared by `icon` or `screenshots`.
- The ZIP cannot contain unlisted images or omit an image named by the manifest.

## “File is not allowed” / unsafe path / duplicate entry

Only root `addon.json`, optional root `README.md`, API v2 root `main.js`, and declared `assets/` images are allowed. Remove hidden files, source maps, `node_modules`, nested folders, duplicate names, backslashes, `..`, absolute paths, or unrelated assets. Some ZIP tools add directory entries; keep the total entry count at or below 12.

## Size limit exceeded

Check both compressed and uncompressed sizes. Current maxima: ZIP 1 MiB, archive entries 12, unpacked total 1 MiB, manifest 48 KiB, JS 256 KiB, 5 images at 192 KiB each/480 KiB total. Compress or remove optional media; do not work around the limit by splitting executable content into unsupported files.

## API call says permission is missing

Check the call against [`API_REFERENCE.md`](API_REFERENCE.md). Most privileged methods require `permissions: ["somtoday.full"]`; sandbox UI, games, widgets, BUX test rewards, and own namespaced storage do not. If a privileged feature is not essential, redesign to avoid the permission. Otherwise, declare it and explain it honestly in the package description and README.

## API v2 code does not start

- Inspect the add-on manager's error/status text and browser console.
- Ensure the source is plain JavaScript, not an ES module; remove `import`, `export`, and top-level `await`.
- Check for syntax errors and APIs not in the reference.
- Use `api.log()` for short, non-sensitive diagnostics.
- Wrap async startup in an async IIFE and catch errors.
- Do not assume `window` or `document` belongs to the SOMtoday page.

## `api.storage` rejects a key

Without `somtoday.full`, use only your exact prefix:

```text
sceAddonData:<your-addon-id>:<your-key>
```

With full permission, only `sceState` and your own add-on-prefixed keys are supported. Do not request `get()` with no key in a no-permission package. Keep each JSON `set` payload under 512 KiB.

## SOMtoday DOM selector returns no match

SOMtoday replaces UI sections during route transitions. Verify the selector on the current page, wait for the relevant view to exist, and handle an empty result. Do not assume a selector from an older Somtoday version will remain stable. Use page DOM methods only with `somtoday.full`.

## Menu item, style, or shortcut does not appear

- Confirm the add-on is enabled and runtime code reached its registration call.
- Confirm the matching API method and arguments are valid.
- Menu actions, page CSS, text replacements, and keyboard shortcuts require `somtoday.full`.
- Check current limits (8 menu items, 12 styles, 24 shortcuts, 50 text-replacement rules).
- For shortcuts, use a modifier and a supported key; do not use reserved browser/editing combinations. Inputs and contenteditable areas intentionally ignore shortcuts.

## Add-on works before navigation but breaks afterward

Treat SOMtoday as an SPA. Re-query the page after route changes, guard missing/detached elements, and avoid retaining DOM nodes indefinitely. Remove broad observers that react to their own changes. Keep retries bounded and clean them up.

## Add-on works after install but disappears on restart/disable

Runtime registrations are recreated from enabled packages when the add-on manager starts. Register tabs/games/widgets/styles/shortcuts/menu actions every time `main.js` runs. Disable/removal stops the runtime and cleans registrations. Persistent user data must use `api.storage` with your own namespace.

## Test checklist before reporting a bug

Include Som++ build/version, browser, add-on API version, whether `somtoday.full` was requested, exact steps, expected/actual behavior, any host/sandbox error, and a minimal source/ZIP. Remove student names, tokens, and private school data from logs and screenshots. See [`AI/CLAUDE.md`](AI/CLAUDE.md) for validation expectations when using an agent.
