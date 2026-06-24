# Hermes Browser Extension v0.1 Test Report

Tested: 2026-06-24 03:56:10 RDT

## Summary

Status: **Phase 1 public-alpha hygiene verification passed locally.**

This report covers deterministic source verification and packaging from the current working tree. It does not claim the GitHub repository exists, and it does not claim a Chrome Web Store release.

## Commands run

```bash
npm run verify
npm run package
```

Additional package smoke checks:

```bash
test -f artifacts/hermes-browser-extension.tar.gz
node --check dist/sidepanel.js
node --check dist/lib/common.mjs
```

## Results

- `npm run test`: 18/18 Node tests passed.
- `npm run check:js`: JavaScript syntax checks passed for extension source files.
- `npm run check:manifest`: manifest validation passed as `Hermes Browser Extension 0.1.0`.
- `npm run package`: built unpacked extension into `dist/` and created `artifacts/hermes-browser-extension.tar.gz`.
- Package archive existence check passed.
- Built `dist/sidepanel.js` and `dist/lib/common.mjs` syntax checks passed.

## Public-alpha scope notes

- Hermes Browser Extension is a load-unpacked public alpha, not a Chrome Web Store listing.
- v0.1 is local-first and read-only.
- Browser/page content is wrapped as untrusted context.
- The loadable folder is `dist/` after running `npm run build` or `npm run package`.

## Remaining manual checks before public release

Before publishing the GitHub repo/release, perform one manual browser smoke test from the freshly built `dist/` folder:

1. Open `chrome://extensions` or `edge://extensions`.
2. Enable Developer mode.
3. Load `dist/` unpacked.
4. Open a normal `https://` page.
5. Open Hermes Browser Extension side panel.
6. Connect to local Hermes Gateway/API server.
7. Ask: `Summarize this page in one sentence.`
8. Confirm the answer uses page context.
