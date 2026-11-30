# WALFIO update feed

These files go in the **public** repository `aviorofficialco-prog/walfio-updates` (branch `main`).
Nothing secret belongs there.

## extension-selectors.json — fix a site without a new release
When ChatGPT, Gemini, Grok or Claude change their page and the extension stops finding the
text box, the send button or the reply:

1. Find the new CSS selector (DevTools → right-click the element → Inspect).
2. Add it under `providers.<id>` (ids: `gemini`, `chatgpt`, `grok`, `claude`, `arena`, `genspark`, `ashna`).
3. Raise `revision` by 1 and commit to `walfio-updates`.

Every installed extension picks it up within 30 minutes (or on Chrome restart). No reinstall.

Allowed fields: lists — `promptInput`, `sendButton`, `responseContainer`, `streamingIndicator`,
`modelPickerButton`, `modelMenuItem`, `reasoningToggle`, `tasksToggle`; single values —
`turnNode`, `completeTurn`, `completeAttr`. Only CSS selectors are accepted; invalid ones are skipped.

Example:
```json
"providers": {
  "chatgpt": {
    "promptInput": ["textarea[aria-label=\"Message ChatGPT\"]"],
    "responseContainer": ["article[data-role=\"assistant\"] .markdown"]
  }
}
```

## App updates
`npm run release:win` in `desktop-app` (with a `GH_TOKEN` that can write to `walfio-updates`)
builds the installer and uploads it, with `latest.yml`, as a GitHub Release there. Installed apps
check at start-up and every 4 hours, download in the background and offer **Restart to update**.
Raise `version` in `desktop-app/package.json` before each release.
