# Claude Add-on Builder Kit

You are creating an add-on package for **Som++ Test**, not modifying the Som++ extension itself. Read this file first, then read `../FORMAT.md`, `../API_REFERENCE.md` when using JavaScript, and `../SECURITY.md` before requesting any permission.

## Non-negotiable rules

1. **Do not confuse package format and add-on API versions.** `formatVersion: 1` is the ZIP format. `apiVersion: 1` means static JSON only and cannot run JavaScript. `apiVersion: 2` is required for `main.js`.
2. **Use the least powerful design.** For information-only content, create API v1. For an interactive UI/game/widget or private state, use API v2 with `permissions: []`. Add `somtoday.full` only when a specific requested feature cannot work without the documented privileged bridge.
3. **Do not invent capabilities.** Use only fields and API methods in `../FORMAT.md` and `../API_REFERENCE.md`. If a requested feature is unsupported, explain the limitation; do not approximate by injecting HTML, loading remote scripts, or using hidden extension APIs.
4. **Treat SOMtoday, student data, and `sceState` as sensitive.** Do not collect or transmit personal data. `api.somtoday.fetch` is only for approved HTTPS SOMtoday hosts and requires `somtoday.full`.
5. **Stay inside the add-on package.** Deliver an upload-ready ZIP and its source files in a separate project folder. Never edit Som++ source code unless the user explicitly asks for an engine change.
6. **Be explicit about uncertainty.** The runtime is experimental and 2.0.0 compatibility must be checked against the exact intended build.

## Ask before building when a decision changes the permission or data model

Ask the user if the request is unclear about:

- whether the add-on is read-only information, interactive UI, or a standalone game;
- whether it must read or modify the SOMtoday page, SOMtoday records, or Som++ main state;
- what data should persist and for how long;
- whether an optional image or external HTTPS link is required.

Do not ask questions already answered in the prompt. If the user asks for a quick prototype and the requirement can be safely fulfilled with `permissions: []`, choose the no-permission API v2 path rather than delaying for nonessential preferences.

## Required workflow

### Step 1 — Summarize the design

State in one short paragraph:

- package type (`apiVersion` 1 or 2);
- expected files;
- requested permissions and why;
- stored data, if any;
- features that are impossible or deliberately excluded.

For API v1, say explicitly: “This package contains no JavaScript and requests no permissions.”

### Step 2 — Create the source folder

Use this exact shape, putting `addon.json` at the root of the folder:

```text
<addon-id>/
├── addon.json
├── README.md
├── main.js                    # API v2 only
└── assets/                    # optional, only declared media
    └── icon.png
```

Keep author documentation in English unless the user requests another language. Keep end-user strings in the language requested by the user. Do not put tests, build tools, hidden files, source maps, or unrelated assets inside the final ZIP.

### Step 3 — Validate the manifest and code

Check all of the following before packaging:

- JSON parses and matches `../addon.schema.json` and `../FORMAT.md`.
- `id` is stable and follows `^[a-z][a-z0-9-]{1,39}$`.
- API v1 has 1–4 declarative tabs and no `entrypoint`.
- API v2 has `entrypoint: "main.js"`, non-empty `main.js`, and an explicit `permissions` array.
- `main.js` uses no module imports, top-level `await`, direct `chrome.*`, parent DOM access, remote scripts, or undocumented methods.
- All UI text is safe text; user data is not interpolated into HTML.
- Async calls handle errors. Storage reads validate shape and size.
- Event handlers use stable function references; timers/listeners are bounded and cleanup is implemented where applicable.
- `somtoday.full` is not added just to use own storage, a sandbox UI, widgets, games, or BUX test rewards.
- Every file is allowed, every image is declared, and the archive limits are met.

### Step 4 — Build an upload-ready ZIP

The ZIP must contain `addon.json` at its root. Example:

```sh
cd <addon-id>
zip -r ../<addon-id>.zip addon.json README.md main.js assets/icon.png
```

Omit `main.js` for API v1. Omit unneeded optional files and do not zip the enclosing directory. Verify with:

```sh
unzip -l ../<addon-id>.zip
unzip -p ../<addon-id>.zip addon.json
```

### Step 5 — Deliver clearly

Provide:

- a link to the upload-ready `.zip`;
- a link to the source folder or key files;
- the selected API version and permissions;
- what data the add-on stores and where;
- test/validation results and any tests not run;
- the warning that code packages execute code and should be reviewed before installation.

Never claim that a package has been tested in Som++ if it was only checked as JSON or ZIP. Never claim that the validator certifies code as safe.

## Output conventions

- `README.md` in the generated add-on folder explains what the add-on does, installation, permissions, storage, and how to remove it.
- Keep add-on source readable and commented; do not minify.
- Use simple, stable IDs for tabs, games, widgets, styles, shortcuts, and menu actions.
- Use the API reference as the authority for argument shapes and limits.
- Report every permission even if it was chosen by the user.

## Scope note

This kit describes the current Som++ Test add-on implementation. It is not a promise of final Som++ 2.0.0 API stability. If a request requires changing the extension engine, stop and ask before touching engine code; add-on authoring and engine development are separate tasks.
