# Add-on Engine Architecture and Current Status

This note documents the implementation in the current Som++ Test branch. For author-facing instructions, see [`README.md`](README.md). The source code is authoritative for the build being tested.

## 1. Architecture overview

1. The Add-ons settings panel accepts ZIP files through the bundled ZIP library.
2. The host validates archive paths, filenames, counts, sizes, manifest fields, API version, code files, and declared media before storing a package.
3. Validated records are stored locally under the extension key `sceAddonsV1`.
4. API v1 declarative tabs are rendered from a constrained JSON grammar using DOM nodes and text content.
5. API v2 `main.js` runs in a manifest-declared MV3 sandbox page. It has no direct `chrome.*` API or parent SOMtoday DOM access.
6. The sandbox communicates with the host using a `MessageChannel`. The host checks every request against an allowlist, payload validators, add-on identity, and permission requirements.
7. Own namespaced storage is available to API v2 add-ons; `sceState` is available only with `somtoday.full`.
8. Disabling/removing a code add-on stops its sandbox runtime and unregisters page/UI resources.

## 2. Package contract

- `format`: `sompp-addon`
- `formatVersion`: `1`
- `apiVersion`: `1` for declarative/no-code packages, `2` for executable sandbox packages
- Required metadata: `id`, `name`, `version`, `description`
- API v1: 1–4 static tabs; no code, permission, or `entrypoint`
- API v2: `entrypoint: "main.js"`; explicit empty permission list or `somtoday.full`; register displayed interactive tabs from `main.js` (static manifest tabs are currently accepted by validation but skipped by runtime sync)
- Allowed files: root `addon.json`, optional root `README.md`, API v2 root `main.js`, and declared images in `assets/`

See [`FORMAT.md`](FORMAT.md) and [`addon.schema.json`](addon.schema.json) for current field and size rules. The schema is a companion to the runtime validator, not a replacement for runtime validation.

## 3. API v2 privilege boundary

`permissions: []` supports sandbox UI, games, text-only Apps widgets, virtual BUX test-game methods, and the add-on's own namespaced storage. It does not permit access to the SOMtoday page or `sceState`.

`permissions: ["somtoday.full"]` permits the documented SOMtoday/Som++ bridge: page DOM operations and page events, Som++ main state, SOMtoday-host requests, styles, text replacement, shortcuts, and safe hamburger-menu actions. It does not provide arbitrary Chrome APIs, general external network access, other websites, browser tabs, downloads, clipboard, or browser management.

The bridge is a security boundary. Any new method must include strict payload validation, permission checks, lifecycle cleanup, and regression tests. Do not expose arbitrary message forwarding or a generic unrestricted host function.

## 4. MV3 sandbox notes

Chrome's MV3 sandbox pages have a separate origin and no extension API access by default. Som++ uses a dedicated iframe/sandbox document and `MessageChannel` to provide an explicit capability API. The sandbox CSP blocks direct external scripts and network access; the host fetch bridge is constrained to HTTPS SOMtoday hosts.

A sandbox does not make supplied code trustworthy. A malicious or faulty add-on can still misuse capabilities the user granted, show misleading UI, or consume CPU. Keep the installation warning and the `somtoday.full` confirmation accurate.

## 5. Implemented surfaces

- API v1 declarative tabs: headings, paragraphs, notices, HTTPS links, and dividers.
- API v2 sandbox tabs and games.
- Own namespaced storage, plus `sceState` with `somtoday.full`.
- Text-only Apps widgets, limited to 12 definitions per add-on.
- Virtual BUX test-game offers and receipts; not real payments or currency.
- Privileged SOMtoday bridge: DOM, styling, text replacement, shortcuts, hamburger-menu actions, and SOMtoday-host requests.

Exact method arguments, return values, permission rules, and limits are in [`API_REFERENCE.md`](API_REFERENCE.md).

## 6. Current limitations and release preparation

- The API is experimental and has no guarantee of forward compatibility before the 2.0.0 release.
- There is no marketplace or signing/verification system described by this package format.
- API v1 is intentionally static; there is no declarative button/callback mechanism.
- API v2 is JavaScript in a sandbox, not a reviewed extension store. Users must trust the source code.
- BUX test receipts are local test objects and are not tamper-proof transactions.
- The runtime currently stores packages and add-on-owned data in local extension storage; cross-device sync is not promised.

Before release, compare docs, schema, examples, tests, permission prompts, and actual runtime behavior. Changes to package limits, bridge methods, or sandbox lifecycle must be documented and tested together.

## 7. Source and tests

- `somplusplus-test/addons.js` — package reader/validator, manager UI, host bridge, lifecycle and permissions.
- `somplusplus-test/addon-sandbox.js` — sandbox API wrapper and runtime callbacks.
- `somplusplus-test/addon-sandbox.html` — sandbox document.
- `somplusplus-test/manifest.json` — extension sandbox and web-accessible resource configuration.
- `tests/addons.mjs` — add-on package and bridge regression tests.

Run `npm run test:addons` from the repository root. Some browser-dependent integration checks may require an installed Playwright browser; record any tests that could not run.
