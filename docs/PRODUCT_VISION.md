# Hermes Browser Extension — Product Vision

> Status: future product vision. v0.1 public alpha is read-only, load-unpacked, local-first, and not a Chrome Web Store release.
> Last updated: 2026-06-23

## What This Is

**Hermes Browser Extension is Hermes Agent, surfaced in Chrome/Edge.**

Same gateway. Same tools. Same memory. Same delegation. Same MCP servers. Same multi-agent stack. Same voice. The side panel is just another surface — like Desktop, the CLI, the TUI, and Telegram.

The browser is where everyone already lives. This extension is how Hermes meets you there. It doesn't replace Desktop or the CLI or the TUI — it adds another layer of experience to Hermes that didn't exist before, and it goes hand in hand with everything already in the Hermes ecosystem ([github.com/NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent), [hermes-agent.nousresearch.com/docs](https://hermes-agent.nousresearch.com/docs)).

Because it talks to the user's local gateway, each user's Hermes in the browser already knows them — their memory, their Honcho profile, their MCP servers, their connected accounts, their preferences. Just like I know you. The browser is not a separate agent; it's the same agent, in a new place.

## What This Is Not

- Not a stripped-down chatbot.
- Not a "send a question, get an answer" widget.
- Not a passive reader that summarizes pages.
- Not a locked-down panel — Hermes can do anything it can do elsewhere; the browser surface just adds browser-native ways to do it.
- Not a replacement for Desktop, the CLI, the TUI, or Telegram. It's a complement.
- Not a side-loaded browser. We don't open a new browser. We act on the one you're already in.

## The Thesis

If you're staring at a tab, Hermes can do anything it can do anywhere else — read, reason, fetch, scrape, search, run code, delegate, call MCP, manage tabs, fill forms, take screenshots, talk to you — and because you're in Chrome, it can also use computer-use-style control of the browser when you ask for it. Nothing is locked behind a wall.

The default is lightweight (just the page is attached), but the moment you ask for more, more is available. The side panel doesn't open a new browser. It acts on the browser you're already in.

## Capability Parity with Desktop/CLI/TUI

| Capability | Desktop | CLI | TUI | Browser (target) |
|---|---|---|---|---|
| Chat with any model | ✓ | ✓ | ✓ | ✓ |
| Session continuity | ✓ | ✓ | ✓ | ✓ |
| Tool use (web, file, code, search) | ✓ | ✓ | ✓ | ✓ |
| MCP servers (VibeLeak, gitnexus, etc.) | ✓ | ✓ | ✓ | ✓ |
| Subagent delegation | ✓ | ✓ | ✓ | ✓ |
| Memory + Honcho profile | ✓ | ✓ | ✓ | ✓ |
| Cron jobs | ✓ | ✓ | ✓ | ✓ (via gateway) |
| Read active page | n/a | n/a | n/a | ✓ (first-class) |
| Read any open tab | n/a | n/a | n/a | ✓ |
| Read a URL the user pastes | via web_extract | via web_extract | via web_extract | ✓ (inline) |
| Run code / execute scripts | ✓ | ✓ | ✓ | ✓ (via gateway proxy) |
| File system access | ✓ | ✓ | ✓ | ✓ (via gateway proxy) |
| Voice dictation (push-to-talk) | ✓ | ✓ | ✓ | ✓ (chrome.tts + Web Speech API) |
| Computer use / browser control | n/a | n/a | n/a | ✓ (chrome.debugger + chrome.automation, on explicit ask) |
| TTS / voice output | ✓ | ✓ | ✓ | ✓ (chrome.tts) |
| Browser-native actions (tabs, navigation, click) | n/a | n/a | n/a | ✓ (chrome APIs) |
| Screenshot / vision | via tool | via tool | via tool | ✓ (chrome.tabs.captureVisibleTab + native vision) |
| Voice / TTS | via tool | via tool | via tool | ✓ (chrome.tts if available) |

The browser surface adds browser-native affordances (the active page, tabs, computer-use-style control of the browser, screenshots, voice via Web Speech) that no other surface has. Everything else is parity — and "everything else" includes the things that matter: subagents, MCP, memory, cron, file ops, code execution, connected accounts.

## Computer Use / Full Browser Control

When the user explicitly asks — "fill out this form," "click the button," "go through these 5 pages and extract the data," "open a new tab and sign me in" — Hermes Browser can act on the browser they're in. Not a side-loaded browser. Not a remote desktop. The actual Chrome window.

How:
- `chrome.debugger` API for low-level DevTools Protocol control (navigation, click, type, screenshot, evaluate JS). Requires explicit `chrome.debugger.attach` per debug session — user sees the yellow bar.
- `chrome.automation` for accessibility-tree-driven interaction (the proper way; safer than pixel coords).
- `chrome.tabs` for tab management.
- `chrome.scripting.executeScript` for in-page actions.

Default is OFF for actions that change page state (click, type, navigate). Always requires explicit user ask. Read actions (read DOM, screenshot, list tabs) are passive and on by default when context-aware.

## Voice

Voice dictation just like Hermes Desktop:
- Push-to-talk (hold space, or click mic icon) → Web Speech API → text into input.
- Voice output (TTS) for Hermes responses → `chrome.tts` or Web Speech API synthesis.
- Per-site quiet list (banking, HR) — voice off, even when push-to-talk is held.
- Voice commands ("Hermes, fetch that page," "Hermes, open new tab") parsed locally, dispatched as slash commands.

## What "Full Hermes" Means in the Side Panel

When the user types anything in the side panel:

1. The message is sent to the local Hermes gateway (`http://127.0.0.1:8642`) over the existing chat-completions or sessions API.
2. The active page snapshot is attached as a system message, same shape as a tool result.
3. The model picks tools as it would in any other surface — `web_search`, `web_extract`, `read_file`, `execute_code`, `delegate_task`, `mcp__vibeleak__*`, `mcp__gitnexus__*`, etc.
4. Tool results stream back into the side panel conversation.
5. Subagent runs appear as nested messages, same as Desktop.
6. The session is tagged `source: hermes_browser` so Desktop groups it under "Hermes Browser."

The user never has to think "do I have to switch to Desktop for this." The answer is no — and if they ask for computer use, voice, or browser control, the answer is also no.

## Concrete UX

### Input bar
- Text input (multiline).
- Context chip above: `📎 Notion page · 2.1k chars · ~520 tok · [expand]` — or `📎 pasted URL · vibeleak.app` — or `📎 selected text · 412 chars`.
- Model picker (existing).
- Session picker (existing, grouped by source).
- Send button.

### Slash commands (native to browser surface)
- `/see` — attach a screenshot of the visible tab.
- `/tab [n]` — switch context to tab n.
- `/tabs` — list all open tabs as context.
- `/open <url>` — open URL in a new tab (browser-native action).
- `/fetch <url>` — fetch and read a URL (web_extract via gateway).
- `/search <query>` — web search via gateway.
- `/code` — run code in the gateway sandbox.
- `/memory` — open memory panel.
- `/mcp` — list available MCP tools.
- `/subagent <task>` — delegate a background task, results stream in when done.
- `/do <task>` — computer-use mode: drive the browser via accessibility tree to complete a multi-step task. Always confirm with the user before mutating page state.
- `/voice` — toggle voice dictation on/off.
- `/speak on|off` — toggle TTS for responses.

### Browser-native capabilities
- Read any open tab on demand.
- Open a URL in a new tab.
- Close, pin, group tabs.
- Fill forms (with explicit user consent per site).
- Capture screenshots.
- Read clipboard.
- Manage downloads.

All gated behind explicit user gesture. No silent actions.

## Architecture (browser-specific layer only)

The extension is a thin shell. All real work happens in the gateway.

```
┌─────────────────────────────────────────┐
│  Chrome / Edge                          │
│  ┌───────────────────────────────────┐  │
│  │ Side Panel (sidepanel.html/js)    │  │
│  │  - chat UI                        │  │
│  │  - model + session picker         │  │
│  │  - context chip                   │  │
│  │  - slash commands                 │  │
│  └───────────────┬───────────────────┘  │
│                  │ chrome.runtime        │
│  ┌───────────────▼───────────────────┐  │
│  │ Background SW (background.js)     │  │
│  │  - tab mgmt, screenshots          │  │
│  │  - routes messages                │  │
│  └───────────────┬───────────────────┘  │
│                  │ http                 │
└──────────────────┼──────────────────────┘
                   │
                   ▼
        ┌──────────────────────┐
        │ Hermes Gateway       │
        │ 127.0.0.1:8642       │
        │                      │
        │  /v1/chat/...        │
        │  /v1/models          │
        │  /api/sessions/...   │
        │  /api/browser/...    │  ← new: page snapshot proxy, cred vault
        │  /api/tools/...      │  ← existing: web, file, code, MCP
        │  /v1/subagents/...   │  ← existing: delegation
        └──────────────────────┘
```

The extension adds:
1. Content script (`content.js`) — page awareness layer.
2. Background SW (`background.js`) — tab mgmt, screenshot capture, message routing.
3. Side panel (`sidepanel.html/js/css`) — chat UI + context chip + slash commands.
4. Adapters (`extension/adapters/*.js`) — site-specific extractors.
5. Two new gateway endpoints: `/api/browser/page-snapshot`, `/api/browser/credentials`.

Everything else (tools, models, sessions, MCP, memory, subagents, cron) is reused unchanged.

## Token Efficiency (still a first-class constraint)

See `PAGE_AWARENESS_PLAN.md` for the full budget table. The principle holds: smallest payload that lets Hermes answer, with visible cost to the user.

Browser-specific additions:
- Slash commands that explicitly request heavy context (`/see`, `/fetch`) show estimated cost before execution.
- Subagent runs from the side panel default to cheap models unless the user picks otherwise.
- Tool result streaming lets the user interrupt expensive runs.

## Why This Wins

For users:
- Lowest-friction surface for the most common workflow (browser + chat).
- No context-switching. No screenshots. No copy/paste.
- Full Hermes power, browser-native convenience.

For Nous:
- Demonstrates the gateway as a real product platform, not just a CLI.
- Browser distribution is huge — extension store is a real channel.
- Proves the API can support third-party UIs.
- Ships the "Hermes meets you where you are" story.

For the hackathon + job:
- It's not a chatbot demo. It's a working client for the entire Hermes stack.
- The diff between this and a stripped-down panel is the whole story.
- "I built a Hermes client in a day" is the pitch.

## Roadmap

### v0.2 — Page awareness + token controls (ship today)
- Layer 1 smart DOM harvest.
- Context chip + auto-attach toggle.
- Capture mode selector (Auto / More / Full / Selection).
- Verification on real tabs.

### v0.3 — Tool parity (ship this week)
- `/fetch <url>` via gateway.
- `/search <query>` via gateway.
- `/code` via gateway.
- `/subagent` via gateway.
- Subagent results stream into side panel.
- `/memory`, `/mcp` panels.

### v0.4 — Browser-native actions (ship next)
- Tab management: list, switch, open, close, pin, group.
- Screenshot via `chrome.tabs.captureVisibleTab`.
- Form fill with explicit per-site consent.
- Clipboard read.

### v0.5 — Voice (Desktop parity)
- Push-to-talk dictation via Web Speech API.
- TTS for responses via `chrome.tts`.
- Voice commands parsed locally and dispatched as slash commands.
- Per-site quiet list.

### v0.6 — Computer use / full browser control (on demand)
- `/do <task>` mode.
- `chrome.automation` accessibility-tree-driven interaction.
- `chrome.debugger` for low-level CDP control when needed.
- Multi-step task execution with confirmation gates.
- "Undo last action" / rollback.

### v0.7 — Adapters + connected accounts (ship as needed)
- Notion, X, Linear, Figma, GitHub, Vercel, Godaddy DNS, Typeform, Perplexity adapters.
- Connected accounts panel (Notion token, Linear token, GitHub token).
- Notion API mode for full DB page extraction.

### v0.8 — Polish + ship
- Accessibility pass.
- Chrome Web Store listing.
- Screenshots, demo video, README.
- Submit to Nous Discord + post the job app.

## Out of Scope (still)

- Building a custom browser (Electron/Chromium fork). Not needed.
- Replacing Desktop/CLI/TUI. They're power surfaces. Browser is the convenience surface.
- Cross-tab context. One tab at a time. Attach manually if you want more.
- Auto-action without consent. Read by default. Act on explicit request.
