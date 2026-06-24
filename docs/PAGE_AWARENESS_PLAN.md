# Hermes Browser Extension — Page Awareness Plan

> Status: planning. Not yet built.
> Owner: Roxas (with Jon)
> Repo: `abundantbeing/hermes-browser-extension`
> Local gateway: `http://127.0.0.1:8642`

## North Star

If you're staring at a page in Chrome, Hermes can read it, reason about it, and act on it — without screenshots, copy/paste, or app-switching. The side panel auto-attaches the page as context, you see what's attached, and you send.

## Hard Constraint: Token Efficiency

Every layer below is designed against a token budget. Defaults assume a Sonnet-class model where every 1k input tokens is real money or real rate-limit. The principle: **attach the smallest payload that lets Hermes answer the user's actual question, and let the model ask for more.**

### Token Budget Policy

| Item | Default | Max | Notes |
|---|---|---|---|
| Auto-attached page text | 2,000 chars | 8,000 chars | Hard cap. User-expandable per turn. |
| Auto-attached headings/structure | 400 chars | 1,200 chars | H1–H3 + section labels only. |
| Auto-attached interactive list | 0 (off) | 60 items | Off by default. On only if user types "click", "button", or asks a "where is X" question. |
| Auto-attached full DOM harvest | never auto | 30,000 chars | Only on explicit `/see page` or "Capture page" button. |
| Auto-attached screenshot | never auto | 1 image | Only on `/see` or user request. Vision costs real tokens. |
| Per-turn context chip overhead | 200 chars | 500 chars | URL + title + adapter name + char count. |
| Re-attach on tab change | only if URL changed AND char delta > 300 | — | Avoid re-sending near-identical snapshots. |
| Background re-harvest | off | once per 5s if dirty | No work unless DOM mutates. |

### Token-Saving Mechanisms

1. **Diff-based re-attach.** Cache the last snapshot per tab by URL hash. On new turn, compute structural diff (added headings, changed paragraphs, new interactive elements). Attach only the delta + a 1-line "since last" pointer.
2. **Lazy interactive extraction.** Buttons/links are not enumerated unless the user asks. DOM harvest is text + structure only by default.
3. **Adapter-aware truncation.** Adapters know what's important on their site. Notion adapter prefers block-level headings + first paragraph + toggled-open content. Skips nested pages unless the URL points at one.
4. **Selection-first fallback.** If the user has selected text, attach only that (≤4k chars) plus 200 chars of context around it. Skip the full page.
5. **Per-site quiet mode.** Some sites (X timeline, YouTube home) are infinite feeds. Adapter returns "scrollable feed, nothing selected, no headings" → auto-attach reduces to title + URL + 0 chars. User must select text or scroll-to-section to get content.
6. **User-visible cost chip.** Side panel shows `📎 2.1k chars · est. ~520 input tokens` next to the attach chip. User sees the cost before sending. Power knob.
7. **Local summarization for large pages.** If harvested text > 8k chars, run a cheap local extractive summary (TextRank or just heading + first-sentence-of-each-block) down to 2k before attaching. Server-side on the gateway, not the extension, so it costs the user's chosen model — not extra round-trips.
8. **No double-attachment.** If the active tab is the Notion page AND the user has selected a paragraph AND a Notion API call succeeded, attach the API result, not the DOM harvest. Pick the highest-fidelity source.
9. **Cached adapter results.** Notion API responses cached for 60s per page slug. Linear, GitHub same. Don't re-fetch on every turn.

## Architecture

### Layer 1 — Generic Smart DOM Harvest (ships first)

Works on ~80% of pages. No per-site code.

**Where:** `extension/content.js` (replace current `collectContext`).

**What it does:**
- MutationObserver-backed rolling buffer of text-bearing nodes with structural role (heading/list/item/button/link/code).
- On request, dump buffer → redact secrets → cap → return.
- Auto-detect scroll containers (`overflow:auto` with `scrollHeight > clientHeight + 400`) and step-scroll in 600px increments, deduping nodes by stable selector, until 2 iterations produce no new content. Restore scroll position.
- Pierce closed shadow roots via `chrome.dom.openOrClosedShadowRoot`.
- Wait for hydration on SPAs: poll for first `[data-block-id]`, `[role="article"]`, `article`, or first non-empty `h1` up to 5s before returning "shell only."
- Return shape: `{ ok, title, url, selectedText, text, headings, structure, charCount, harvestedAt, scrollStrategy }`.

**Token behavior:** Returns up to 2k chars by default. Caller (side panel) decides what to keep.

### Layer 2 — Side Panel UX (ships with Layer 1)

**Where:** `extension/sidepanel.js`, `extension/sidepanel.html`, `extension/sidepanel.css`.

**Components:**
- **Context chip** above the input. Shows: `📎 [adapter or "DOM"] · 2.1k chars · ~520 tok`. Click to expand inline preview (truncated, collapsible). X to detach.
- **Auto-attach toggle.** Default ON. Per-site override stored in `chrome.storage.local`. Off sites never attach.
- **Capture mode selector** in expanded view: `Auto (2k)` / `More (8k)` / `Full DOM (30k)` / `Selection only`. User picks per turn.
- **Tab-aware switching.** Side panel reads active tab on focus. If tab changes and URL differs, show small "↻ refresh" hint — don't auto-re-harvest on every focus.

**Token behavior:** Chip is the user's cost-control surface. They see what they're about to send.

### Layer 3 — Adapter Framework

**Where:** `extension/adapters/index.js` + one file per adapter in `extension/adapters/<site>.js`.

**Shape:**
```js
// extension/adapters/notion.js
export default {
  id: 'notion',
  match: (url) => /notion\.so|notion\.com/.test(url),
  extract: async (ctx) => { /* DOM or API */ },
  tokenCost: 'low' | 'medium' | 'high',
  supportsApi: true,
};
```

**Registry** dispatches by eTLD+1. First adapters: Notion (DOM), X (DOM, handle extraction), Linear (DOM). Each is 50–150 lines.

**Token behavior:** Adapter declares `tokenCost`. Side panel uses it to color the chip and warn if user is about to attach a high-cost page.

### Layer 4 — Connected Accounts (Direct API)

**Where:** `extension/sidepanel.js` (Settings drawer) + gateway endpoints.

**Gateway endpoints to add:**
- `POST /api/browser/credentials` — store/retrieve encrypted creds. Token never sent to LLM unless user explicitly attaches.
- `POST /api/browser/page-snapshot` — proxy adapter API calls. Takes `{ adapter, url, args }`. Returns structured snapshot. This avoids CORS and keeps tokens server-side.

**Storage:** Hermes gateway encrypts creds at rest with a key derived from the Windows user SID via `cryptography.fernet` or similar. Extension never sees raw tokens.

**Token behavior:** API results are usually MORE compact than DOM harvest (Notion returns structured blocks, not rendered HTML). Often cheaper to send.

### Layer 5 — Vision Fallback

Only on `/see` slash command or explicit "Capture screenshot" button. Uses `chrome.tabs.captureVisibleTab` (requires user gesture — the button click satisfies this). Vision costs real tokens, so:
- Default: off, manual only.
- Chip shows `🖼 1 image · est. ~1,200 tok` before send.

## File Changes (project root)

| File | Change | Layer |
|---|---|---|
| `extension/content.js` | Replace `collectContext` with smart harvest | 1 |
| `extension/background.js` | Add message router for adapter API calls via gateway | 4 |
| `extension/sidepanel.js` | Context chip, expand, toggle, capture mode, settings drawer | 2 |
| `extension/sidepanel.html` | Markup for chip + drawer | 2 |
| `extension/sidepanel.css` | Styling for chip + drawer | 2 |
| `extension/adapters/index.js` | Registry + dispatch | 3 |
| `extension/adapters/notion.js` | Notion DOM + API adapter | 3, 4 |
| `extension/adapters/x.js` | X timeline + post adapter | 3 |
| `extension/adapters/linear.js` | Linear issue/cycle adapter | 3 |
| `extension/manifest.json` | Add `chrome.dom.openOrClosedShadowRoot` (no, actually that's content-script only — no manifest change needed) | — |
| Hermes gateway API file (location depends on local Hermes install) | Add `/api/browser/credentials` and `/api/browser/page-snapshot` | 4 |

## Verification Plan

1. **Layer 1 on real tabs.** X timeline tab (you're on it now), Notion page (yesterday), Vercel domain settings. Verify harvested text is real content, not "loading…"
2. **Layer 1 on virtualized.** Open a long Notion page (5,000+ blocks). Verify scroll-and-collect hits the bottom.
3. **Layer 1 token counts.** Measure char count on 10 representative tabs. Confirm default ≤ 2k for most.
4. **Layer 2 chip.** Verify chip shows correct adapter name, char count, estimated tokens. Verify expand preview works. Verify toggle persists across restarts.
5. **Layer 3 adapters.** Notion adapter on a real DoneByVerde page. X adapter on a tweet thread. Linear adapter on a cycle.
6. **Layer 4 API mode.** Connect Notion integration token. Open a Notion DB page. Verify API snapshot is more compact and complete than DOM harvest.
7. **Layer 5 vision.** Click screenshot button. Verify image attached, chip shows cost.
8. **Diff-based re-attach.** Send a message. Without changing the page, send another. Verify second message has minimal/no re-attach.
9. **Per-site quiet mode.** Open X home feed. Verify auto-attach reduces to title + URL only.

## Decisions Needed From Jon

a) **Auto-attach on by default?** My pick: yes, with per-site override. Reasoning: it's the whole point of the extension. Sensitive sites (banking, HR) can be added to quiet list manually.

b) **Where do credentials live?** My pick: Hermes gateway at `127.0.0.1:8642`, encrypted at rest, never sent to LLM unless explicitly attached. Extension never sees raw tokens. Reasoning: keeps blast radius small, leverages existing gateway auth model, allows server-side rate limiting per provider.

c) **Ship order.** My pick: Layer 1 + Layer 2 as v0.2 today. Layer 3 adapters as v0.3 over the week. Layer 4 creds as v0.4 once v0.2 is in your hands for a few days. Layer 5 vision is already partially supported (chrome devtools MCP can screenshot — could wire to that instead of building it in extension).

## Open Questions

- Should diff-based re-attach use a real diff algo (jsdiff) or just "new headings + new text since last hash"? Real diff is more accurate, slightly more code.
- For Notion DB pages (board view), DOM harvest gives us the visible cards. Notion API gives us the full DB. Default to API when token is connected, DOM otherwise?
- Should the side panel show a running session total of tokens attached this session? Useful for credit awareness but adds chrome.
- For Layer 5 vision — use `chrome.tabs.captureVisibleTab` from the extension, OR delegate to the chrome-devtools MCP server you already have running? MCP path is cleaner (no new permissions), extension path is one-click. Lean MCP.

## Risks

- **Virtualization detection false positives.** Some sites use nested scroll containers. Could thrash. Mitigation: depth limit of 3, explicit container selection in adapters.
- **MutationObserver overhead.** Aggressive observation on heavy SPAs (Figma, Google Docs) can cost browser perf. Mitigation: debounce 250ms, pause when tab is hidden.
- **Closed shadow root access.** `chrome.dom.openOrClosedShadowRoot` is a content-script API and works in MV3. Confirmed available. Some sites (Notion) may use iframes instead — fall back to same-origin iframe walking.
- **Token creep.** Even with all safeguards, a user clicking "Full DOM (30k)" on every turn will burn credits. Chip shows cost, that's the safety. Could add a session total meter later.
- **Adapter drift.** Sites change DOM. Adapters break silently. Mitigation: adapter smoke test on extension load, warning chip if adapter returns empty for a matched URL.

## Out of Scope

- Building a custom browser (Electron/Chromium fork). Not needed.
- Replacing the existing Desktop/CLI/TUI surfaces. Browser is the lowest-friction surface; the others stay.
- Cross-tab context. One tab at a time. If user wants multi-tab, they attach manually.
- Auto-action (clicks, form fills). Read-only awareness. Action layer is a separate v1.0.
