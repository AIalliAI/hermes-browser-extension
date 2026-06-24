# Hermes Browser Extension Local Setup

This guide is for running Hermes Browser Extension as a public alpha from source.

## Build the unpacked extension

From the repo root:

```bash
npm install
npm run build
```

The loadable unpacked extension is generated at:

```text
dist/
```

Load that folder in Google Chrome, Microsoft Edge, Brave, Comet, or another Chromium browser with Side Panel API support.

## Enable Hermes API Server

Hermes Browser Extension talks to your local Hermes Gateway/API server. Use Hermes config when available:

```bash
hermes config set API_SERVER_ENABLED true
hermes config set API_SERVER_HOST 127.0.0.1
hermes config set API_SERVER_PORT 8642
hermes config set API_SERVER_KEY your-strong-local-secret
hermes gateway
```

If editing `.env` directly, keep values local and use placeholders in docs/issues:

```bash
API_SERVER_ENABLED=true
API_SERVER_HOST=127.0.0.1
API_SERVER_PORT=8642
API_SERVER_CORS_ORIGINS=*
API_SERVER_KEY=<your-local-secret>
```

Do not bind the Hermes API server publicly for this alpha. It can access the real Hermes runtime and tools.

## Verify the API server

```bash
curl http://127.0.0.1:8642/health
# HERMES_AUTH should be your full local Authorization header value.
curl -H "Authorization: ${HERMES_AUTH}" http://127.0.0.1:8642/v1/models
```

## Configure the extension

1. Open the Hermes Browser Extension side panel by clicking the extension icon.
2. Use **Connect to Hermes** if your local Hermes Desktop/gateway supports approval.
3. Otherwise click **Manual setup** and enter:

```text
Gateway URL:  http://127.0.0.1:8642
API key:      your local API_SERVER_KEY value
Session ID:   hermes-browser-extension
Session title: Hermes Browser Extension
```

4. Click **Test connection**.
5. Click **Save settings**.
6. Open a normal `https://` page and ask: `Summarize this page in one sentence.`

## Notes

- The extension prefers persisted Hermes session APIs and falls back where supported.
- Context is included directly in each user turn and wrapped as untrusted data.
- v0.1 is read-only: it does not click, type, submit forms, or drive browser state.
- Browser internal pages and obvious sensitive categories are restricted.
