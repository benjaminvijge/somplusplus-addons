# Add-on Lifecycle

This describes the current add-on manager's lifecycle. It is useful when writing stateful API v2 packages and when verifying disable/update/remove behavior.

## 1. Package import and preview

1. The user selects a ZIP in **Settings → Add-ons**.
2. The host checks file extension and compressed size, opens the archive, validates paths/counts/unpacked size, reads root `addon.json`, validates the manifest and checks code/media files against their declarations.
3. The preview reports metadata, code presence, images, requested permissions, and whether an installed add-on with the same ID would be replaced.
4. The user confirms installation and any trust/permission prompts.

Do not treat preview as execution or verification of code. A package can be structurally valid and still contain unsafe or broken JavaScript.

## 2. Install and update

The host stores the manifest, source, media, enabled state, and installation timestamp in local extension storage under the add-on manager's own key. A new package ID creates an entry. An existing package with the same ID replaces its stored record after user confirmation.

When the manager syncs enabled packages:

- API v1 static tabs are rebuilt from the validated manifest.
- API v2 code is launched in a sandbox runtime; the host creates its bridge and executes `main.js` once.
- Static and runtime tabs, games, widgets, BUX test offers, menu items, and bridge registrations are made available while the runtime is active.

An update must preserve the package ID. Do not assume that user-owned namespaced storage is migrated or reset automatically; explicitly maintain compatibility in add-on code.

## 3. Runtime startup and registration

The sandbox announces readiness, receives the code, executes it, and reports load errors. `main.js` should synchronously register its tab/game definitions and may start async work. Register every runtime feature on each startup; runtime registrations are not a permanent catalogue.

A code tab renderer runs when the host opens that tab. The sandbox root is cleared before rendering. A game renderer runs when the user launches that game. Avoid creating global timers or observers during every render unless the renderer also removes them.

## 4. Disable, remove, and update cleanup

Stopping an API v2 runtime closes the active game, calls its cleanup function if supplied, clears games/offers/widgets, removes registered tabs and hamburger items, removes bridge event listeners and keyboard shortcuts, removes installed stylesheets, disconnects the text-replacement observer, conditionally restores text nodes, closes the message port, removes the sandbox iframe, and discards the runtime record.

The user-owned namespaced extension-storage keys are not a runtime registration. Do not rely on disable/remove to erase or migrate the add-on's persisted data. Explain how users can reset such data if your add-on provides that feature.

For clean teardown in your own code:

- keep a reference to each callback; do not add and remove two different anonymous functions;
- clear each `setTimeout`/`setInterval` you create;
- disconnect each observer you create;
- call the matching API unregister method when a feature is no longer needed;
- make cleanup safe to run more than once;
- do not leave intervals or handlers running after closing a game/view.

## 5. Rendering and route changes

SOMtoday is a single-page application. Navigation can replace page nodes without a full reload. A code add-on using `somtoday.full` must expect selectors to return zero nodes, recheck after route changes when necessary, and avoid retaining detached nodes. Use bounded observers and avoid a broad observer that reacts to the add-on's own mutations indefinitely.

The sandbox UI is separate from the page DOM. Switching tabs replaces the sandbox content; any app-level state needed across renders should be held in the add-on closure or its own namespaced storage.

## 6. Failure handling

A load/render/bridge failure can be caused by malformed code, a rejected permission check, invalid input, a closed runtime, or unavailable SOMtoday DOM/storage. Catch expected failures and present a useful, non-sensitive message. Do not silently retry a failing privileged request forever.

For BUX test receipts, process each receipt idempotently, store its receipt ID in the add-on's own state, then acknowledge it. These receipts are local test objects, not secure transactions.

## 7. Recommended lifecycle test matrix

| Scenario | Expected result |
|---|---|
| Fresh API v1 install | Declarative tab appears; no code runtime or permission request. |
| Fresh API v2 no-permission install | Sandbox features appear; SOMtoday bridge methods reject. |
| Fresh API v2 full-permission install | Elevated warning shown; only documented bridge methods work. |
| Open/close a dynamic tab repeatedly | Each render is stable; listeners do not multiply. |
| Open/close a game repeatedly | Game cleanup runs; no old timers or handlers remain. |
| Disable then re-enable | Runtime resources disappear, then registrations return once. |
| Update same ID | New code/manifest replaces old version; compatible user data remains valid. |
| Remove | Tabs, menu actions, styles, listeners, iframe, and game overlay disappear. |
| Navigate across SOMtoday pages | Missing nodes do not crash the add-on; page-backed features reattach safely. |
| Malformed storage or invalid bridge payload | Request fails gracefully without corrupting unrelated data. |
