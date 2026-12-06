# Add-on Package Format

This document specifies the package accepted by the current Som++ Test add-on manager.

## 1. The three version fields

| Field | Current value | Meaning |
|---|---:|---|
| `format` | `"sompp-addon"` | Identifies the package family. |
| `formatVersion` | `1` | Version of the ZIP and manifest envelope. This does **not** mean JavaScript API v1. |
| `apiVersion` | `1` or `2` | Selects the declarative API or the executable sandbox API. |

Use `apiVersion: 1` for an all-data package. Use `apiVersion: 2` only when the package needs `main.js`.

## 2. ZIP layout

`addon.json` must be a file at the ZIP root, not inside a containing folder. The archive may contain only:

```text
addon.json                 required
README.md                  optional, plain Markdown documentation
main.js                    required only for API v2
assets/<filename>.png      optional, only when named by icon/screenshots
assets/<filename>.jpg      optional
assets/<filename>.jpeg     optional
assets/<filename>.webp     optional
```

No nested source code, libraries, HTML files, CSS files, fonts, arbitrary data, hidden files, dot-directories, symbolic links, or unlisted images are accepted. Images must be directly under `assets/`; use a simple filename containing letters, digits, dot, underscore, or hyphen. Every image in the ZIP must be declared in `icon` or `screenshots`, and every declared image must exist in the ZIP.

Example API v1 archive:

```text
my-addon.zip
├── addon.json
└── README.md
```

Example API v2 archive with an icon:

```text
my-addon.zip
├── addon.json
├── main.js
├── README.md
└── assets/
    └── icon.png
```

ZIP directory entries may count toward the entry limit. Prefer a minimal archive and avoid adding unnecessary directory entries.

## 3. Manifest fields

All manifest fields are case-sensitive. The runtime rejects unknown top-level fields and unknown fields inside tabs and content blocks. Keep the manifest minimal.

| Field | Required | Rules |
|---|---:|---|
| `format` | Yes | Exactly `sompp-addon`. |
| `formatVersion` | Yes | Exactly the number `1`. |
| `apiVersion` | Yes | Number `1` or `2`. |
| `id` | Yes | 2–40 characters; lowercase ASCII letters, digits, hyphens; starts with a letter; regex `^[a-z][a-z0-9-]{1,39}$`. Choose a permanent, globally distinctive ID. |
| `name` | Yes | Non-empty, at most 64 characters after whitespace normalization. |
| `version` | Yes | Non-empty, at most 32 characters. SemVer such as `1.0.0` is recommended, although the current runtime treats this as a string. |
| `description` | Yes | Non-empty, at most 240 characters after whitespace normalization. |
| `permissions` | No for API v1; required by schema for API v2 | Allowed values: none, or `somtoday.full`. Ask for the latter only when needed. |
| `tabs` | Required for API v1; optional for API v2 | Up to 4 static tabs. API v1 needs at least 1. Each tab has a unique ID, title, content array, and optional location. |
| `entrypoint` | API v2 only | Exactly `main.js`. Omit for API v1. |
| `icon` | No | Optional path to one declared PNG/JPG/JPEG/WebP in `assets/`. |
| `screenshots` | No | Optional array of at most 4 distinct image paths in `assets/`. |

The runtime currently accepts `permissions` omitted as an empty list for API v1. For API v2, explicitly write `"permissions": []` when no permission is requested. `permissions: ["somtoday.full"]` is the only elevated permission currently supported.

## 4. API v1 declarative tabs

API v1 supports 1–4 tabs. Every tab contains `id`, `title`, and `content`:

```json
{
  "id": "getting-started",
  "title": "Getting started",
  "location": "settings",
  "content": [
    { "type": "heading", "text": "Welcome" },
    { "type": "paragraph", "text": "This is plain text, not HTML." },
    { "type": "notice", "text": "This package cannot read student data." },
    { "type": "link", "text": "Documentation", "url": "https://example.org/docs" },
    { "type": "divider" }
  ]
}
```

Rules:

- Tab IDs are unique within the package and match `^[a-z][a-z0-9-]{1,29}$`.
- Title is 1–40 characters after normalization.
- `location` is `settings` (default) or `navigation`.
- A tab may have at most 32 content blocks.
- A text block (`heading`, `paragraph`, `notice`) has a non-empty `text` of at most 500 characters.
- A `link` has non-empty text (max 500) and an absolute HTTPS URL. The host opens links in a new tab with `noopener noreferrer`.
- A `divider` has only `{ "type": "divider" }`.
- The renderer creates DOM elements and assigns text with `textContent`; content is not interpreted as HTML or JavaScript.
- API v1 has no code, no storage, no callbacks, no network permission, no DOM access, and no permission requests.

## 5. API v2 code packages

An API v2 manifest must contain `entrypoint: "main.js"`. The ZIP must include a non-empty `main.js` at its root. The code runs in Som++'s sandbox page and calls supported methods through `api`; see [`API_REFERENCE.md`](API_REFERENCE.md).

A minimal no-permission manifest:

```json
{
  "format": "sompp-addon",
  "formatVersion": 1,
  "apiVersion": 2,
  "id": "study-helper",
  "name": "Study Helper",
  "version": "1.0.0",
  "description": "A self-contained study helper.",
  "permissions": [],
  "entrypoint": "main.js"
}
```

To request full access, change `permissions` to `["somtoday.full"]`. Do not declare `main.js` for API v1, and do not include a `main.js` in an API v1 ZIP.

The validator accepts a `tabs` field on API v2 manifests, but the current `syncTabs()` implementation skips those static manifest tabs when `entrypoint` is present. Do not rely on API v2 manifest tabs being displayed; register interactive tabs from `main.js` with `api.ui.registerTab()`. The current runtime accepts at most 4 dynamically registered tabs per add-on.

## 6. Current package limits

These limits are enforced by the current add-on engine (`somplusplus-test/addons.js`):

| Limit | Maximum |
|---|---:|
| Compressed ZIP file | 1 MiB |
| ZIP entries | 12 |
| Total uncompressed contents | 1 MiB |
| `addon.json` | 48 KiB |
| `main.js` | 256 KiB |
| Images | 5 files, 192 KiB each, 480 KiB combined |
| Static content blocks per tab | 32 |
| Static tabs | 4 |
| Dynamic code tabs | 4 |
| Registered games | 8 |
| Registered widgets | 12 |
| Installed stylesheets | 12 |
| Keyboard shortcuts | 24 |
| Hamburger menu actions | 8 |

These are implementation limits, not a promise that future releases will keep the same numbers. The installer validates paths and rejects traversal patterns, duplicate filenames, unknown files, malformed manifests, missing assets, and code/media size violations.

## 7. Installation and updates

Users install a ZIP from **Settings → Add-ons**. The manager previews the package, metadata, and permissions before installation. Installing a package with an existing ID replaces that add-on after confirmation. A user can enable, disable, or remove installed packages.

The current installer requires a trust acknowledgement for code packages. A package requesting `somtoday.full` also displays the elevated warning and requires the user to type `INSTALLEREN`. Do not describe the add-on as verified, reviewed, or safe merely because the ZIP validator accepts it.

## 8. Versioning guidance for add-on authors

- Keep `id` stable across updates to the same product.
- Increase `version` whenever shipped behavior or package contents change.
- Do not change `apiVersion` to the add-on's own release number.
- Do not reuse an ID for a different product.
- Preserve data compatibility in your own storage namespace; provide explicit migration code when a stored schema changes.
- Test both fresh installation and update-in-place, including disable and remove.
- For Som++ 2.0.0, verify the exact release build and update this documentation if package behavior changes.
