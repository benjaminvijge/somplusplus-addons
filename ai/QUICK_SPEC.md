# Machine-Oriented Add-on Quick Specification

Use this as a compact reference when generating a Som++ Test add-on. For complete details, see [`../FORMAT.md`](../FORMAT.md), [`../API_REFERENCE.md`](../API_REFERENCE.md), and [`../SECURITY.md`](../SECURITY.md).

## Package identity

```json
{
  "format": "sompp-addon",
  "formatVersion": 1,
  "apiVersion": 1,
  "id": "lowercase-id",
  "name": "Display name",
  "version": "1.0.0",
  "description": "Short description"
}
```

- Root file in ZIP: `addon.json`.
- `formatVersion` is always numeric `1` for this package generation.
- `apiVersion: 1`: no code; requires 1–4 manifest tabs; omit `entrypoint`; no permissions.
- `apiVersion: 2`: requires root `main.js`, `entrypoint: "main.js"`, and `permissions: []` or `["somtoday.full"]`.
- Never infer that `apiVersion: 1` can execute JS.

## Identifier patterns

- Package ID: `^[a-z][a-z0-9-]{1,39}$`.
- Tab/game/widget/style/shortcut/menu item ID: `^[a-z][a-z0-9-]{1,29}$`.
- Keep IDs stable and unique within the add-on.

## API v1 tab blocks

`location`: `settings` (default) or `navigation`.

Allowed blocks only:

```json
{ "type": "heading", "text": "1..500 chars" }
{ "type": "paragraph", "text": "1..500 chars" }
{ "type": "notice", "text": "1..500 chars" }
{ "type": "link", "text": "1..500 chars", "url": "https://..." }
{ "type": "divider" }
```

At most 32 blocks/tab, 4 tabs/package, tabs need unique IDs and titles max 40 chars. Content is plain text; no HTML/JS, no callbacks.

## API v2 capability shortlist

- No permission required: sandbox UI tabs, standalone games, safe text widgets, virtual BUX game test rewards, own namespaced storage.
- `somtoday.full` required: page DOM bridge, `sceState`, Somtoday host fetch, page CSS, exact page text replacement, shortcuts, hamburger actions.
- Own storage key: `sceAddonData:<addon-id>:<custom-key>`.
- Use only methods listed in `../API_REFERENCE.md`; bridge calls are asynchronous Promises.

## ZIP limits in current build

- ZIP 1 MiB; 12 entries; unpacked total 1 MiB.
- Manifest 48 KiB; `main.js` 256 KiB.
- Up to 5 declared images, 192 KiB each, 480 KiB combined; PNG/JPG/JPEG/WebP only, in `assets/`.
- Allowed files only: root `addon.json`, optional root `README.md`, API v2 root `main.js`, declared `assets/*` media.

## Build and verify

```sh
# Run from add-on source directory; omit main.js for API v1.
zip -r ../addon.zip addon.json README.md main.js
unzip -l ../addon.zip
unzip -p ../addon.zip addon.json
```

Do not include the enclosing folder in the ZIP path. Re-check actual limits and the manifest schema before delivery.
