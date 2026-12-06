# Add-on Security and Permissions

## 1. Threat model

Add-ons are user-supplied ZIP files. A valid manifest and an accepted ZIP prove only that the package passed structural checks. They do not prove that code is safe, accurate, or privacy-preserving. In particular, JavaScript add-ons can contain bugs, mislead users, manipulate data available to their granted APIs, or freeze their sandbox.

Install code only when you trust its author and have reviewed its source. The current trust prompt is not a security audit.

## 2. API v1: data-only by construction

An API v1 add-on has no `main.js`, no permission, no callback, and no storage method. The host validates a small JSON structure and renders allowed block types with DOM APIs and `textContent`. Links must use HTTPS and open separately with `noopener noreferrer`. Content cannot run HTML or JavaScript.

If a feature needs interaction or computation, use API v2 rather than expanding the API v1 data grammar with executable fields.

## 3. API v2 isolation

The current implementation runs code in a manifest-declared MV3 sandbox page. Add-on code has no direct `chrome.*` APIs and cannot directly reach the parent SOMtoday document. It receives a narrow `api` wrapper and may use its own sandbox `document` and `window`.

Host requests pass through a `MessageChannel` bridge. The parent validates method names, add-on identity, permissions, payload types, and size. The sandbox has no direct external network connection; the supported host-fetch method allows only HTTPS on the current SOMtoday host or `*.somtoday.nl`.

This boundary reduces capability; it does not make untrusted code harmless. Bugs, CPU loops, bad UX, or abuse of an explicitly granted bridge remain possible.

## 4. Permissions

### `permissions: []`

Use for sandbox-local UI, games, widgets, virtual BUX test rewards, and namespaced storage. The add-on cannot call page DOM, `sceState`, page styles/text/shortcuts/menu methods, or the SOMtoday fetch bridge.

### `permissions: ["somtoday.full"]`

This is a broad bridge permission. It enables documented APIs for SOMtoday DOM reads/writes and page events, `sceState`, SOMtoday-host requests, page CSS, text replacement, keyboard shortcuts, and safe text actions in the native hamburger menu. It still does not provide arbitrary `chrome.*`, arbitrary websites, browser tabs, downloads, clipboard, or browser management.

Treat the permission as full access within the Som++/SOMtoday integration. A page mutation can disrupt SOMtoday, and a request can read or change school records allowed to the logged-in user. Do not request it for convenience, own storage, or styling the isolated sandbox UI.

## 5. Privacy rules for authors

- Collect only what is needed for the stated feature.
- Do not log, persist, or expose credentials, session tokens, personal identifiers, grades, timetables, or student records unless essential and explicitly requested.
- Never transmit school or student data to a third-party host. The supported network bridge is intentionally limited to SOMtoday hosts.
- Explain data storage and deletion in the add-on README.
- Validate stored values as untrusted input; older versions or corrupted storage may have different shapes.
- Use own namespaced storage (`sceAddonData:<addon-id>:...`) for private add-on state.
- Make irreversible or consequential changes explicit to the user; prefer preview and confirmation.
- Do not include remote code or use a loader that executes code fetched at runtime.

## 6. Safe implementation guidance

- Build DOM using `createElement` and `textContent`; avoid HTML string interpolation.
- For `api.dom.setHTML` or `insertHTML`, treat the value as executable page markup and use only on a target the add-on owns. Do not insert user-controlled HTML.
- Use narrow, stable page selectors and handle a missing node gracefully.
- Bound timers, observers, storage values, and update loops. Avoid polling when an event or one-shot lookup works.
- Keep API calls asynchronous and catch errors. A missing permission or unavailable SOMtoday route is a normal recoverable condition.
- Make cleanup idempotent. Remove listeners, timers, observers, CSS, menu items, shortcut registrations, and temporary page nodes.
- Do not hide a failure by reporting “success”; surface actionable errors without disclosing personal data.

## 7. ZIP validator is not a code sandbox substitute

The ZIP validator rejects unsupported paths, unknown files, duplicates, malformed manifests, oversized entries, and missing/undeclared images. It does not inspect the semantic safety of `main.js`. Do not rely on file validation as code review. Review every source file in an API v2 package and test its behavior with the least privilege possible.

## 8. Reporting and release readiness

Before a 2.0.0 release, verify:

- the permission warning accurately lists all capabilities;
- every bridge method has host-side validation and a regression test;
- disable, update, and removal clean up active runtime resources;
- malformed ZIPs and malformed bridge requests fail closed;
- docs, schema, examples, and tests match the same release build;
- privacy claims match actual code and network behavior.

The current implementation is experimental. Any discrepancy between this document and the exact release build must be escalated and resolved before publishing a compatibility claim.
