# Hermes Browser Extension Public Alpha Release Plan

> Status: planning artifact. This is **not** approval to execute GitHub, git commits, repo creation, or upstream PRs. Execute phase-by-phase after Jon Komet approves the next phase.
>
> Prepared for: **Jon Komet** (`@abundantbeing`)
> Project root: `D:/Documents/HERMES_BROWSER`
> Target repo: `https://github.com/abundantbeing/hermes-browser-extension`
> Target release: `v0.1.0-alpha`
> Date: 2026-06-24

## Goal

Publish Hermes Browser Extension as an open-source, load-unpacked Chrome/Edge extension for Hermes users. The v0.1 public alpha should let users clone the repo, build the extension, load `dist/` unpacked, connect to their local Hermes API server/gateway, and send browser page context into a real Hermes session.

This is **not** a Chrome Web Store launch yet. This is an ecosystem/open-source launch: public GitHub repo first, Hermes users can install manually or ask their Hermes agent with Computer Use to help load it.

## Recommended positioning and naming

> **Hermes Browser Extension is not a browser chatbot. It is a browser-native side panel for the real Hermes Agent runtime.**

Expanded version:

> Hermes Browser Extension connects Chrome/Edge browser context to your local Hermes Agent gateway. It reuses the models, tools, skills, sessions, memory, and MCP servers already configured in Hermes. v0.1 is intentionally local-first, read-only, and load-unpacked.

### Product name decision

Use **Hermes Browser Extension** for this public GitHub repo and alpha release.

Why:

- It is accurate: v0.1 is a Chrome/Edge extension loaded unpacked by the user.
- It avoids misleading users into expecting a standalone browser download.
- It leaves room for a future **Hermes Browser** product: a separate native macOS/Linux/Windows downloadable browser app, closer to how Hermes Desktop is distributed.
- It creates a clean product ladder: extension first as an open-source ecosystem surface; native browser later as a fuller product built on the extension's groundwork.

Recommended naming map:

| Layer | Name | Distribution | Scope |
|---|---|---|---|
| v0.1 public alpha | Hermes Browser Extension | GitHub repo, load unpacked | Chrome/Edge side panel connected to local Hermes Gateway |
| future product | Hermes Browser | macOS/Linux/Windows app downloads | Standalone Hermes-native browser experience built from the extension groundwork |

Suggested repo name: `abundantbeing/hermes-browser-extension`.

Reserve `abundantbeing/hermes-browser` for the future native browser product, or use it later as an umbrella/landing repo only after the native app exists.

## Research and upstream context checked

### Hermes docs and repo signals

- Hermes docs describe the API server as an OpenAI-compatible HTTP endpoint that exposes Hermes as a backend for external frontends.
  - Relevant docs: `https://hermes-agent.nousresearch.com/docs/user-guide/features/api-server`
  - Key endpoints: `/v1/chat/completions`, `/v1/responses`, `/v1/runs`, `/api/sessions`, `/api/jobs`, `/v1/models`, `/v1/capabilities`, `/v1/skills`, `/v1/toolsets`.
- API server defaults to local host/port: `http://127.0.0.1:8642`.
- API server security docs warn that it grants access to the agent runtime and tools, including terminal/file operations; public docs must tell users to keep it on localhost and use a strong `API_SERVER_KEY`.
- Hermes docs explicitly position the API server for external UIs like Open WebUI, LobeChat, LibreChat, NextChat, ChatBox, and SDK clients. Hermes Browser Extension is the same category: another frontend for the Hermes runtime.
- Hermes architecture favors a narrow core and capability at the edges. A separate community extension repo + small docs PR aligns better than adding the whole browser extension to Hermes core.
- Hermes `AGENTS.md` contribution rubric favors edge expansion, real E2E validation, and avoiding new core model-tool footprint. Hermes Browser Extension should pitch itself as an edge surface using the existing API server, not as a core tool addition.
- Hermes docs sidebar currently has likely placement options:
  - `website/docs/user-guide/features/api-server.md` already exists under Features → Management.
  - `website/docs/integrations/index.md` references API Server under IDE & Programmatic Access.
  - A future upstream docs PR could add `website/docs/integrations/hermes-browser-extension.md` and update `website/sidebars.ts` under Integrations, or add a subsection to `api-server.md` linking to the community extension.

### Chrome extension docs signals

- Chrome Side Panel API is the correct UI primitive for persistent browser-side experiences.
- `chrome.sidePanel` requires Chrome 114+.
- Load-unpacked install flow is a normal developer/alpha path: `chrome://extensions` → Developer mode → Load unpacked → select a folder containing `manifest.json`.

## Current local repo facts from audit

- `D:/Documents/HERMES_BROWSER` is **not yet a git repository**.
- GitHub CLI is authenticated as `abundantbeing`.
- `abundantbeing/hermes-browser-extension` should be created for the extension alpha. Reserve `abundantbeing/hermes-browser` for the future native browser product unless Jon intentionally wants an umbrella repo.
- Existing verification passed:
  - `npm run verify` ✅
  - 18 Node tests passed ✅
  - JS syntax checks passed ✅
  - manifest check passed ✅
  - `npm run package` built `dist/` and `artifacts/hermes-browser-extension.tar.gz` ✅
- Existing license file is MIT and already includes:
  - `Copyright (c) 2026 Jon Komet`
- Hard blocker before public git:
  - `backups/.env.current.20260622175348.bak` exists and must be quarantined outside the public repo before any git init/stage/push.
- Current repo has no `.gitignore`; must add one before git init.

## Release principle

Ship a truthful, polished alpha. Do not overclaim.

### v0.1 can promise

- Chrome/Edge MV3 side panel.
- Local-first connection to Hermes API server/gateway.
- Persisted Hermes Browser Extension session.
- Active tab/page context.
- Selected text/open tab awareness if implemented in current code.
- Streaming responses and fallback path if current implementation supports both.
- Page content wrapped as untrusted browser context.
- Read-only browser behavior.
- No Chrome Web Store requirement.

### v0.1 must not promise

- Chrome Web Store availability.
- One-click install.
- Official Nous/Hermes endorsement unless/ until accepted upstream.
- Browser control/clicking/typing/form submission.
- Safe handling of every sensitive site category.
- No-risk prompt-injection protection.
- Native Desktop approval flow.

## Public repo file scope

### Commit these

```text
.gitignore
README.md
LICENSE
SECURITY.md
package.json
manifest.json
Copy_Hermes_Browser_API_Key.cmd
extension/
scripts/
tests/
docs/
.github/workflows/verify.yml          # recommended
CONTRIBUTING.md                        # recommended
CHANGELOG.md                           # recommended
```

### Do not commit these

```text
node_modules/
dist/
artifacts/
tmp/
backups/
.env
.env.*
*.bak
```

## Phase 1 — Public repo hygiene

**Goal:** Make the folder safe to initialize as a public GitHub repo.

- [ ] Confirm no one else is actively editing `D:/Documents/HERMES_BROWSER`.
- [ ] Create `.gitignore` with:

```gitignore
node_modules/
dist/
artifacts/
tmp/
backups/
.env
.env.*
*.bak
.DS_Store
Thumbs.db
```

- [ ] Move `D:/Documents/HERMES_BROWSER/backups/` out of the project, for example:

```text
D:/Documents/PRIVATE_BACKUPS/HERMES_BROWSER/backups/
```

- [ ] Run a secret scan over staged-eligible text files before git init/stage:
  - Check for `sk_live`, `sk_test`, `ghp_`, `gho_`, `Bearer ...`, `API_SERVER_KEY=<real value>`, private key markers, JWT-like long tokens.
- [ ] Keep placeholder examples only:

```bash
API_SERVER_KEY=<your-local-secret>
API_SERVER_KEY=change-me-local-dev
```

- [ ] Verify there are no project-local `.env` files.

## Phase 2 — Package metadata cleanup

**Goal:** Make GitHub metadata clean without changing runtime behavior.

Modify `package.json` to include public repo metadata while keeping npm publishing disabled:

```json
{
  "name": "hermes-browser-extension",
  "version": "0.1.0",
  "private": true,
  "description": "Browser-native side panel for Hermes Agent — connect web context to your local Hermes runtime.",
  "type": "module",
  "author": "Jon Komet",
  "license": "MIT",
  "homepage": "https://github.com/abundantbeing/hermes-browser-extension#readme",
  "repository": {
    "type": "git",
    "url": "https://github.com/abundantbeing/hermes-browser-extension.git"
  },
  "bugs": {
    "url": "https://github.com/abundantbeing/hermes-browser-extension/issues"
  },
  "scripts": {
    "test": "node --test tests/*.test.mjs",
    "check:js": "node --check extension/sidepanel.js && node --check extension/background.js && node --check extension/content.js && node --check extension/lib/common.mjs",
    "check:manifest": "node scripts/check-manifest.mjs",
    "verify": "npm run test && npm run check:js && npm run check:manifest",
    "build": "node scripts/build.mjs",
    "package": "npm run build && node scripts/package.mjs"
  },
  "engines": {
    "node": ">=20"
  }
}
```

Notes:

- Keep `private: true`; this blocks accidental npm publish and does not affect GitHub visibility.
- MIT is the right license because Hermes itself is MIT and this is intended as an open ecosystem extension.
- The `LICENSE` already correctly names Jon Komet.

## Phase 3 — README rewrite plan

**Goal:** README should work for three audiences:

1. Hermes users who want to try the extension.
2. Hackathon/Nous/Teknium readers who need the product story fast.
3. Contributors who may improve the extension.

### README structure

```md
# Hermes Browser Extension

Browser-native side panel for Hermes Agent — connect web context to your local Hermes runtime.

> Created by Jon Komet (`@abundantbeing`). Community extension for Hermes Agent by Nous Research.

[badges]

## What it is

Hermes Browser Extension is not a browser chatbot. It is a Chrome/Edge side panel for the real Hermes Agent runtime. It talks to your local Hermes Gateway/API server, so it can use the models, tools, skills, sessions, memory, and MCP servers already configured in Hermes.

This repo is specifically for the **extension**. A future standalone **Hermes Browser** can become a separate macOS/Linux/Windows app built on the groundwork from this extension.

## Status

Public alpha. Load unpacked. Read-only browser context. Chrome Web Store support is not part of v0.1.

## Features

- Chrome/Edge side panel powered by MV3.
- Connects to local Hermes API server at `http://127.0.0.1:8642`.
- Sends active page/browser context to a persisted Hermes session.
- Streams Hermes responses and tool progress where available.
- Wraps webpage text as untrusted context.
- Uses local extension storage for Gateway URL/API key.
- No debugger permission, no native messaging, no click/type/form-submit actions in v0.1.

## Demo / Screenshots

Add one hero screenshot and, if ready, a short GIF/video link.

## Requirements

- Hermes Agent installed and working.
- Hermes Gateway API server enabled.
- Node.js 20+.
- Chrome, Edge, Brave, or another Chromium browser with Side Panel API support.

## Quick start

### 1. Clone and build

```bash
git clone https://github.com/abundantbeing/hermes-browser-extension.git
cd hermes-browser-extension
npm install
npm run build
```

### 2. Load unpacked

1. Open `chrome://extensions` or `edge://extensions`.
2. Enable Developer mode.
3. Click Load unpacked.
4. Select the `dist/` folder.
5. Click the Hermes extension icon to open the side panel.

### 3. Enable Hermes API server

```bash
hermes config set API_SERVER_ENABLED true
hermes config set API_SERVER_KEY your-strong-local-secret
hermes gateway
```

If using `.env` directly:

```bash
API_SERVER_ENABLED=true
API_SERVER_HOST=127.0.0.1
API_SERVER_PORT=8642
API_SERVER_KEY=<your-local-secret>
API_SERVER_CORS_ORIGINS=*
```

### 4. Verify Hermes API server

```bash
curl http://127.0.0.1:8642/health
curl -H "Authorization: Bearer <your-local-secret>" http://127.0.0.1:8642/v1/models
```

### 5. Connect the extension

- Gateway URL: `http://127.0.0.1:8642`
- API key: your local `API_SERVER_KEY`
- Session ID: `hermes-browser-extension`
- Title: `Hermes Browser Extension`

## Install with Hermes / Computer Use

You can ask Hermes to help install it:

```text
Install Hermes Browser Extension from https://github.com/abundantbeing/hermes-browser-extension. Clone it, run npm install, run npm run build, then use computer use to open chrome://extensions, enable Developer mode, load the dist folder unpacked, and help me connect it to my local Hermes Gateway API server. Do not reveal or print my API key.
```

## Security model

Summarize `SECURITY.md`:

- Localhost only by default.
- Strong bearer key required.
- API server can expose full Hermes tool capability; do not bind it publicly.
- Page content is untrusted and wrapped as data.
- v0.1 is read-only: no click/type/submit.
- No `debugger`, `nativeMessaging`, `cookies`, `history`, `downloads`, or `bookmarks` permissions.

## Troubleshooting

Common issues:

- API server not running.
- Wrong API key.
- Missing CORS setting.
- Loaded repo root instead of `dist/`.
- Browser too old for side panel.
- Extension cannot read browser internal pages.

## Development

```bash
npm test
npm run check:js
npm run check:manifest
npm run verify
npm run build
npm run package
```

## Roadmap

- Native connect/approval flow with Hermes Desktop.
- Better model/session picker parity.
- Chrome Web Store packaging later.
- Permissioned browser-control MCP bridge.
- Screenshot/vision workflow.
- VibeLeak and other operator workflows.

## Relationship to Hermes Agent

Hermes Agent is an open-source project by Nous Research. Hermes Browser Extension is a community extension by Jon Komet that connects to the local Hermes API server. It is designed to live at the edge of the ecosystem without adding core tool-schema footprint.

## Author

Built by Jon Komet (`@abundantbeing`).

## License

MIT. See `LICENSE`.
```

### README style rules

- Be honest: use `alpha`, `load unpacked`, `read-only`, `local-first`.
- Do not imply official Nous endorsement unless accepted by maintainers.
- Keep Jon Komet visible near top and in Author section.
- Link Hermes docs:
  - `https://hermes-agent.nousresearch.com/docs`
  - `https://hermes-agent.nousresearch.com/docs/user-guide/features/api-server`
- Link upstream Hermes repo:
  - `https://github.com/NousResearch/hermes-agent`

## Phase 4 — Supporting docs files

**Goal:** Make the repo feel like a real open-source project, not just a code dump.

### `CONTRIBUTING.md`

Create a short contributor guide:

```md
# Contributing

Thanks for helping improve Hermes Browser Extension.

## Development

- Node.js 20+
- `npm run verify` before opening a PR
- Keep v0.1 read-only unless a proposal explicitly changes the permission model

## Security-sensitive changes

Open an issue before adding permissions like `debugger`, `nativeMessaging`, `downloads`, `cookies`, `history`, `bookmarks`, or browser-control behavior.

## Relationship to Hermes Agent

This repo is a community extension for Hermes Agent and should avoid changes that require Hermes core modifications unless discussed upstream.
```

### `CHANGELOG.md`

Create:

```md
# Changelog

## v0.1.0-alpha — 2026-06-24

- First public alpha.
- Chrome/Edge MV3 side panel.
- Local Hermes Gateway/API connection.
- Active page context capture.
- Streaming response support with fallback.
- Read-only browser context model.
```

### `.github/workflows/verify.yml`

Recommended minimal CI:

```yaml
name: verify

on:
  push:
    branches: [main]
  pull_request:

jobs:
  verify:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - run: npm run verify
      - run: npm run package
```

Note: Hermes Agent itself pins GitHub Actions by SHA for core supply-chain hardening, but this repo can start with tags for speed. If we want maximum rigor, pin `actions/checkout` and `actions/setup-node` by commit SHA before public launch.

## Phase 5 — Visual assets

**Goal:** Make the repo instantly understandable.

Minimum:

- [ ] One hero screenshot of side panel connected to Hermes on a real web page.
- [ ] One screenshot of settings/connect state.
- [ ] Optional 20–45 sec demo video/GIF.

Recommended paths:

```text
docs/assets/hermes-browser-hero.png
docs/assets/hermes-browser-settings.png
docs/assets/hermes-browser-demo.gif
```

Do not commit raw Discord screenshots unless intentionally public. Use Discord reactions in hackathon submission materials if appropriate, but keep README cleaner.

## Phase 6 — Verification before git

**Goal:** Prove the public repo is safe and usable.

Run:

```bash
cd /d/Documents/HERMES_BROWSER
npm run verify
npm run package
```

Fresh build smoke:

```bash
rm -rf dist
npm run build
```

Check package archive exists:

```bash
test -f artifacts/hermes-browser-extension.tar.gz && echo OK
```

Secret scan:

```bash
# Keep this conceptual if shell tooling differs. Goal: no real keys/tokens in staged files.
# Search for token-like strings and private-key markers before staging.
```

Manual browser smoke:

- [ ] Open Chromium browser.
- [ ] Go to `chrome://extensions`.
- [ ] Enable Developer mode.
- [ ] Load `D:/Documents/HERMES_BROWSER/dist` unpacked.
- [ ] Open normal `https://` page.
- [ ] Open Hermes Browser Extension side panel.
- [ ] Configure `http://127.0.0.1:8642` and local API key.
- [ ] Test connection.
- [ ] Ask: `Summarize this page in one sentence.`
- [ ] Confirm it answers using page context.

## Phase 7 — Initialize git and create public repo

**Goal:** Push a clean public alpha repo to `abundantbeing/hermes-browser-extension`.

Do this only after Jon approves execution.

```bash
cd /d/Documents/HERMES_BROWSER

git init
git branch -M main

git add \
  .gitignore \
  README.md \
  LICENSE \
  SECURITY.md \
  CONTRIBUTING.md \
  CHANGELOG.md \
  package.json \
  manifest.json \
  Copy_Hermes_Browser_API_Key.cmd \
  extension \
  scripts \
  tests \
  docs \
  .github/workflows/verify.yml

git status --short
git diff --cached --check
git commit -m "feat: publish Hermes Browser Extension alpha"

gh repo create abundantbeing/hermes-browser-extension \
  --public \
  --description "Browser-native side panel for Hermes Agent — connect web context to your local Hermes runtime." \
  --source . \
  --remote origin \
  --push
```

After push, set repo topics:

```bash
gh repo edit abundantbeing/hermes-browser-extension \
  --add-topic hermes-agent \
  --add-topic browser-extension \
  --add-topic chrome-extension \
  --add-topic edge-extension \
  --add-topic ai-agent \
  --add-topic sidepanel \
  --add-topic local-first \
  --add-topic nous-research
```

Verify remote:

```bash
gh repo view abundantbeing/hermes-browser-extension --web
```

## Phase 8 — Create GitHub release

**Goal:** Give users an obvious alpha artifact while keeping clone/build as primary install path.

```bash
npm run package

gh release create v0.1.0-alpha artifacts/hermes-browser-extension.tar.gz \
  --title "Hermes Browser Extension v0.1.0 Alpha" \
  --notes "First public alpha of Hermes Browser Extension: a local Chrome/Edge side panel for Hermes Agent. Load unpacked, connect to your local Hermes Gateway, and send browser context into Hermes sessions."
```

Release notes should include:

```md
## Install

Clone/build is recommended:

```bash
git clone https://github.com/abundantbeing/hermes-browser-extension.git
cd hermes-browser-extension
npm install
npm run build
```

Then load `dist/` unpacked in Chrome/Edge.

## Status

Developer alpha. Local-first. Read-only browser context. Not yet on Chrome Web Store.
```

## Phase 9 — Hermes upstream ecosystem submission

**Goal:** Get Hermes Browser Extension recognized as part of the Hermes ecosystem without adding extension code to Hermes core.

Preferred path: small docs PR or issue/discussion first.

### Option A — Docs PR

Add:

```text
website/docs/integrations/hermes-browser-extension.md
```

Update:

```text
website/sidebars.ts
```

Add under Integrations:

```ts
'integrations/hermes-browser-extension',
```

Candidate PR title:

```text
docs: add Hermes Browser Extension community extension
```

Candidate PR summary:

```md
Adds a short documentation page for Hermes Browser Extension, a community Chrome/Edge side panel extension that connects browser context to the local Hermes API server.

Repo: https://github.com/abundantbeing/hermes-browser-extension

Why this fits Hermes:
- Uses existing API server/gateway surface.
- Keeps browser UI outside core.
- Adds no new model-tool schema footprint.
- v0.1 is local-first and read-only.
- Page text is wrapped as untrusted context.
```

Candidate docs page outline:

```md
---
title: Hermes Browser Extension
description: Community Chrome/Edge side panel extension for connecting browser context to Hermes Agent
---

# Hermes Browser Extension

Hermes Browser Extension is a community Chrome/Edge side panel extension by Jon Komet that connects browser context to a local Hermes Agent API server.

:::info Community extension
Hermes Browser Extension lives outside the Hermes Agent core repo. It uses the existing API server and follows a local-first, read-only v0.1 design.
:::

## What it does

- Opens Hermes in a browser side panel.
- Sends active page context to a local Hermes session.
- Streams responses from the Hermes API server.
- Lets users work with browser context without copying/pasting.

## Install

Link to repo and load-unpacked instructions.

## Requirements

- Hermes API server enabled.
- Chrome/Edge with side panel support.

## Security

- Keep API server on localhost.
- Use strong API key.
- v0.1 is read-only.
- Page content is untrusted data.
```

### Option B — Issue/discussion first

Open an issue:

```text
Community integration: Hermes Browser Extension side panel for local browser context
```

Use this if maintainers prefer discussion before docs PR.

### Why not submit code into Hermes core now?

- Bigger review surface.
- Browser extension release cadence differs from core Hermes.
- Chrome extension permissions/security need independent iteration.
- Hermes architecture favors capability at the edges and API/MCP/plugin surfaces.
- Public alpha repo proves demand and stabilizes before any core coupling.

## Phase 10 — Public post / Discord follow-up

**Goal:** Convert the demo momentum into testers and contributors.

Draft:

```text
Hermes Browser Extension is up as a public alpha:
https://github.com/abundantbeing/hermes-browser-extension

It’s a Chrome/Edge side panel that connects browser context to your local Hermes Agent gateway. Not Chrome Web Store yet — clone, build, load unpacked, connect to your local API server.

v0.1 is intentionally read-only/local-first:
- active page context
- persisted Hermes Browser Extension session
- streaming Hermes responses
- untrusted page-context wrapping
- no debugger/nativeMessaging/browser-control permissions yet

Feedback welcome. If you want, you can even ask Hermes + Computer Use to install/load it for you.
```

## Acceptance criteria

Public alpha is ready when:

- [ ] `backups/`, `tmp/`, `dist/`, `artifacts/`, and env files are excluded from git.
- [ ] No real secrets detected in commit scope.
- [ ] README explains what Hermes Browser Extension is in first 10 seconds.
- [ ] README includes Jon Komet attribution.
- [ ] LICENSE is MIT with Jon Komet copyright.
- [ ] `npm run verify` passes.
- [ ] `npm run package` passes.
- [ ] Fresh manual load-unpacked install works from `dist/`.
- [ ] Extension connects to local Hermes API server.
- [ ] A basic page-context prompt works.
- [ ] GitHub repo is public at `abundantbeing/hermes-browser-extension`.
- [ ] GitHub release `v0.1.0-alpha` exists.
- [ ] Upstream Hermes docs PR or issue is drafted/submitted.

## Six-hour timeline

### Hour 0–1: Safety + metadata

- Add `.gitignore`.
- Quarantine `backups/`.
- Add package metadata.
- Add CONTRIBUTING/CHANGELOG/CI.

### Hour 1–2: README rewrite

- Rewrite README to public alpha standard.
- Add install with Hermes/Computer Use section.
- Add security model summary.
- Add Jon Komet attribution.

### Hour 2–3: Verify and screenshot

- Run `npm run verify` and `npm run package`.
- Manual load-unpacked smoke.
- Capture hero screenshot.

### Hour 3–4: GitHub repo

- Initialize git.
- Stage explicit files only.
- Commit.
- Create public repo.
- Push.
- Add repo topics.

### Hour 4–5: Release + public docs polish

- Create `v0.1.0-alpha` release.
- Verify clone/build instructions from a fresh checkout or temp folder if time allows.
- Update README links if needed.

### Hour 5–6: Hermes ecosystem submission

- Draft/submit Hermes docs PR or issue.
- Post Discord follow-up with repo link.
- Save final verification notes.

## Risk register

| Risk | Mitigation |
|---|---|
| Secret accidentally committed | `.gitignore`, quarantine backups, secret scan before staging, explicit `git add` only |
| Overclaiming official status | Use “community extension”; do not imply official Nous endorsement |
| API server exposure risk | README warns localhost only + strong key; no public bind instructions |
| Users load wrong folder | README repeats: load `dist/`, not repo root |
| CORS confusion | Document `API_SERVER_CORS_ORIGINS=*` for localhost alpha and explain why |
| Chrome Store expectation | State “not Chrome Web Store yet” near top |
| Browser control safety concerns | v0.1 read-only; no debugger/nativeMessaging; browser control roadmap only |
| GitHub repo includes local junk | Explicit staging list; no `git add .` |

## Next phase gate

Before executing anything beyond this plan, Jon should approve **Phase 1: public repo hygiene**.

Suggested next instruction:

```text
Approve Phase 1. Add .gitignore, quarantine backups, add repo metadata/docs skeleton, but do not git init or create the GitHub repo yet.
```
