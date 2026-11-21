# Architecture and development

BetterMint uses vanilla HTML, CSS, and JavaScript with no frontend bundler and no runtime npm dependencies.
The local engine bridge uses Python 3.10 or newer with `websockets>=13.0`.

```mermaid
flowchart LR
    Popup["options.html / options.js"]
    Storage["chrome.storage.sync + local"]
    Loader["loader.js (content script)"]
    Mint["Mint.js (Chess.com page)"]
    Server["EngineWS/main.py"]
    Book["EngineWS/polyglot.py"]
    Engine["UCI Engine Subprocess"]

    Popup -->|single-key writes| Storage
    Popup -->|tabs.sendMessage| Loader
    Popup -.->|uci probe over WebSocket| Server
    Storage -->|read options| Loader
    Loader <-->|DOM CustomEvents| Mint
    Mint <-->|WebSocket UCI| Server
    Server -->|book lookup| Book
    Server <-->|stdin / stdout| Engine
```

## Repository layout

- `BetterMint/manifest.json` defines the Manifest V3 extension with `storage`, `declarativeNetRequest`, and `https://*.chess.com/*` host permissions.
- `BetterMint/rules.json` defines declarative network request rules that block `/service/fair-play/*` XHR requests, `*play-monitor*` scripts and XHR requests, and `chess.com` `csp_report` requests, and remove `Content-Security-Policy-Report-Only`, `Report-To`, and `Reporting-Endpoints` headers on `chess.com` document and script responses.
- `BetterMint/js/loader.js` runs as a content script at `document_start` on `https://*.chess.com/*`. It bridges `chrome.storage` and `chrome.runtime.onMessage` to the page context through DOM `CustomEvent` messages and injects `js/Mint.js`.
- `BetterMint/js/Mint.js` runs in the page inside an immediately invoked function expression. It attaches to Chess.com `wc-chess-board` and `chess-board` elements, manages the WebSocket Universal Chess Interface client, tracks full move history, draws hints and move analysis, maintains the evaluation bar, runs human-like Auto Move timing, and runs Auto Queue.
- `BetterMint/html/options.html`, `BetterMint/css/options.css`, and `BetterMint/js/options.js` implement the options popup UI, live Universal Chess Interface option probing, saved configs, theme switching, and storage persistence.
- `BetterMint/css/evalbar.css` styles the fixed-position floating evaluation bar.
- `EngineWS/main.py` runs the asynchronous WebSocket server that manages engine subprocesses, handshake validation, concurrency limiting, and crash reporting.
- `EngineWS/polyglot.py` implements the pure-Python Polyglot `.bin` board tracker, Zobrist hasher, binary search reader, and weighted move picker.

## Message and storage flow

1. `options.js` writes individual changed extension options to `chrome.storage.sync` as single-key updates and broadcasts changes to open `https://*.chess.com/*` tabs through `chrome.tabs.sendMessage`.
2. `options.js` stores per-engine custom Universal Chess Interface options, saved configs, the active config name, and the selected popup theme in `chrome.storage.local`.
3. `loader.js` listens for `BetterMintGetOptions` from `Mint.js`, reads `chrome.storage.sync` plus the matching per-engine key from `chrome.storage.local`, and replies with `BetterMintSendOptions`.
4. When `loader.js` receives an `UpdateOptions` runtime message from `options.js`, it attaches any saved per-engine Universal Chess Interface options and dispatches `BetterMintUpdateOptions` to `Mint.js`.
5. If Chrome invalidates the content script context after an extension reload, `loader.js` checks `chrome.runtime.id` and `chrome.storage.sync` and detaches its `BetterMintGetOptions` listener.

## Engine synchronization and reconnection

- `UciEngineClient` in `Mint.js` validates `ws://` and `wss://` URLs before connecting, clears advertised `supportedUciOptions` on reconnect, reconnects with exponential backoff from 500 milliseconds to 30 seconds, pauses while the tab is hidden, and reconnects immediately on focus, visibility change, or position updates.
- Fatal `info string Error:` lines from EngineWS stop automatic reconnect loops until the user reconnects or switches engines.
- `GameController.syncPositionHistory` builds `position startpos moves ...` or `position fen <anchor> moves ...` commands from Chess.com move history or incremental ply tracking so engines and `PolyglotBoard` receive complete game history. If a position command cannot be tracked by `PolyglotBoard`, EngineWS clears the tracked board state so book lookups fall back to the engine.
- Before starting a new search, switching engines, or applying Universal Chess Interface options, `UciEngineClient` sends `stop` and waits up to 1000 milliseconds for `bestmove`. If the timeout expires, it resumes queued callbacks and increments a stale-move counter to discard late `bestmove` lines. Active searches are also stopped on `gameOver` and single-page app board detachment, and null bestmoves (`(none)`, `0000`, or same-square moves) are ignored cleanly.

## Testing and verification

BetterMint uses zero-dependency standalone Node.js tests for extension logic and contracts, Python `unittest` suites (including real loopback WebSocket + subprocess tests) for EngineWS, and a manual Chromium checklist for real browser layout and live Chess.com integration.

### Automated checks

```bash
for f in BetterMint/tests/test_*.js; do node "$f"; done
python3 -m unittest discover -s EngineWS/tests -v
python3 BetterMint/tests/smoke_browser.py            # offline popup + real EngineWS in Chromium
python3 BetterMint/tests/smoke_browser.py --live     # also verify live Chess.com DNR + eval bar
```

- **Node.js suites (`BetterMint/tests/test_*.js` + `helpers.js`)**: Verify cross-boundary option/manifest/CSP/DNR contracts, UCI handshake and `stop` serialization, live engine switching and reconnection, move quality scoring, legal move resolution, position history, book tracking, human-like timing, eval bar formatting and `requestAnimationFrame` coalescing, and popup state/UCI probing.
- **Python suites (`EngineWS/tests/test_*.py` + `helpers.py`)**: Verify Polyglot Zobrist hashing, binary book search, config fallback, origin/path/option security guards, crash forwarding, and real `127.0.0.1` WebSocket + subprocess round-trips.
- **CDP browser smoke test (`BetterMint/tests/smoke_browser.py`)**: Uses your installed Chrome/Chromium and `EngineWS`'s `websockets` package (zero extra dependencies) to load the unpacked extension, click through real popup controls (themes, `<input type="range">` inline badges, auto-scroll, Configs popover, live EngineWS UCI probing), verify subprocess cleanup, and optionally (`--live`) verify Chess.com DNR report-only CSP stripping and responsive eval bar alignment. Pass `--headed` to watch it run visibly or `--chrome /path/to/chrome` to pick a specific browser binary.

### Manual browser verification checklist

Run this checklist in Chromium after changing popup CSS/HTML, `rules.json`, `manifest.json`, or Chess.com DOM selectors—things Node mocks cannot prove:

- **Extension load & MV3 CSP**: Reload unpacked `BetterMint/` in `chrome://extensions` with zero errors or warnings.
- **Popup visual & keyboard UX**:
  - Cycle all four themes (`Dark`, `Light`, `Black`, `Chess.com`) and confirm contrast and icons.
  - Expand/collapse `Search Options`, `UCI Options`, and `Advanced Timing`; verify smooth disclosure transitions and unclipped focus outlines on Tab navigation.
  - Drag sliders and click slider value badges to inline-edit exact unaligned numbers (e.g., `320` ms movetime, `12345` nodes); confirm `Enter`, `Escape`, `blur`, and subsequent slider drag step snapping behave cleanly.
  - Toggle `Auto Queue` and `Auto Move` near the bottom of the popup and confirm auto-scroll reveals expanded sub-panels above the sticky footer.
  - Save, reload, and delete a custom config profile in the Configs popover.
- **Live Chess.com & EngineWS integration**:
  - Open a Chess.com board and confirm hints, move analysis markings, and floating evaluation bar attach cleanly at both desktop (`>=960px`) and compact (`<960px`) widths, and re-attach across SPA game transitions.
  - Confirm DevTools Network (Doc response) has no `Content-Security-Policy-Report-Only`, `Report-To`, or `Reporting-Endpoints` headers and Console shows zero report-only CSP spam.
  - Switch engine URLs mid-game, confirm EngineWS logs clean `[ENGINE STOP]` / `[ENGINE SPAWN]` transitions with no orphan engine processes after closing the tab, and verify Polyglot book hits/exits and optional Auto Move / Auto Queue on a test game.

## Publishing docs/BetterMint.wiki to GitHub Wiki

1. Enable Wikis in your GitHub repository settings and create an initial `Home` page in the GitHub web interface once to initialize the wiki repository.
2. Clone the wiki repository locally:

```bash
git clone https://github.com/y9felix/BetterMint.wiki.git
```

3. Copy the Markdown pages and `images/` directory from `docs/BetterMint.wiki/` into the cloned wiki directory, commit, and push to `master`.
