# Research Notes — Hermes Browser v0.1

This file captures the product/design research used to scope the local Hermes Browser extension.

## Perplexity Comet

Source: <https://www.perplexity.ai/hub/blog/introducing-comet>

Useful product ideas:

- Comet frames the browser assistant as a shift from navigation to cognition: tabs become part of one intelligent interface.
- Its assistant is positioned as a sidecar that can compare what you are reading with what you already read.
- It emphasizes asking questions anywhere they occur, highlighted text as a curiosity trigger, and multi-tab context.
- It promises action-oriented workflows such as buying, emailing, booking, and briefing — but those are higher-risk features.

What we copied for v0.1:

- Side panel / sidecar mental model.
- Active page + open tabs as context.
- Selected text as first-class context.
- "What am I looking at?" and "compare tabs" quick actions.

What we deferred:

- Full browser automation.
- Purchases, email sending, booking, and other irreversible actions.
- Proactive background browsing.

## Claude in Chrome

Sources:

- <https://support.claude.com/en/articles/12012173-get-started-with-claude-in-chrome>
- <https://support.claude.com/en/articles/12902428-using-claude-in-chrome-safely>

Useful product ideas:

- Claude runs directly in Chrome's side panel while the user browses.
- It can read pages, click buttons, and handle repetitive browser tasks.
- It has a clear "ask before acting" safety model for agentic workflows.
- It groups browser work, supports multi-tab workflows, and uses site-aware suggestions.
- Its higher-power mode uses permissions such as `debugger`, `scripting`, `tabGroups`, `webNavigation`, `nativeMessaging`, and `unlimitedStorage`.

Security findings that matter for Hermes:

- Prompt injection is the main browser-agent risk: hidden webpage instructions can try to redirect the model.
- JavaScript/action execution can access the same data as the user's browser session.
- Browser-agent products should block or restrict high-risk categories such as banking, crypto, password managers, healthcare, government/tax, and purchases.
- High-risk actions should require confirmation.

What we copied for v0.1:

- Side panel UI.
- Page reading through `scripting`/content scripts.
- Open tab and active tab awareness.
- Local-only settings and stored shortcuts.
- Safety language that treats page content as untrusted.

What we intentionally did not copy yet:

- `debugger` permission.
- Automated clicking/typing/submission.
- Native messaging.
- Workflow recording/scheduling.
- Background browser task execution.

## Chrome extension APIs

Sources:

- Side Panel API: <https://developer.chrome.com/docs/extensions/reference/api/sidePanel>
- Tabs API: <https://developer.chrome.com/docs/extensions/reference/api/tabs>
- Content scripts: <https://developer.chrome.com/docs/extensions/reference/manifest/content-scripts>
- Scripting API: <https://developer.chrome.com/docs/extensions/reference/api/scripting>
- Storage API: <https://developer.chrome.com/docs/extensions/reference/api/storage>

Implementation constraints:

- `chrome.sidePanel` is available in Chrome 114+ and supports persistent extension UI next to the active tab.
- The side panel is an extension page; it cannot directly read the webpage DOM. It needs a content script.
- `chrome.tabs` needs the `tabs` permission to see sensitive tab fields like URL and title.
- `chrome.scripting` can inject `content.js` into already-open pages where static content script injection missed.
- `chrome.storage.local` is the right place for local settings/API key in a v0.1 local extension.

## Hermes API Server constraints

Sources:

- Hermes docs: <https://hermes-agent.nousresearch.com/docs/user-guide/features/api-server>
- Local source: `gateway/platforms/api_server.py`

Useful endpoint choices:

- `/api/sessions` can create a persisted session row with `id` and `title`.
- `/api/sessions/{session_id}/chat/stream` streams assistant deltas and tool progress over SSE.
- `/api/sessions/{session_id}/chat` provides a non-streaming fallback.
- `/v1/chat/completions` works for OpenAI-compatible clients but is less direct for the named "Hermes Browser" session UX.
- `/v1/responses` supports named conversations, but the `/api/sessions` path maps better to a visible Hermes session.

Important CORS note:

- The current API server CORS middleware only allows explicitly configured origins, or `*`.
- For local unpacked extension use, `API_SERVER_CORS_ORIGINS=*` is the simplest working default with `API_SERVER_HOST=127.0.0.1` and a strong bearer key.
- A later upstream PR could add first-class support for `chrome-extension://...` origins and `X-Hermes-Session-Key` in `Access-Control-Allow-Headers`.

## v0.1 design decision

Build a local read-only side panel first:

1. Prove the browser-context assistant workflow.
2. Persist the conversation under a visible Hermes session named `Hermes Browser`.
3. Keep permissions limited compared to Claude's full agentic extension.
4. Defer browser control to v0.2 via a separate MCP bridge and explicit confirmation model.
