# Pixel Browser

Web links in Herdr's terminals open in terminal-browser, a real browser drawn inside a pane, and terminal-browser's agent features (point at an element, record) drive Herdr through a bridge.

![Pixel Browser](preview.png)

This is the brief for building Pixel Browser from an empty folder. The files in this repo are one build of it.

## What you see

- **After a Cmd-click on `https://…`**: a split to the right of the clicked pane running terminal-browser (Chromium drawn with the Kitty graphics protocol), on that URL. A second link in the same tab opens as a new browser tab.
- **The optional WEB pill** (`props.part = "status"`, 72 px): `#181825`, a 1 px `#313244` left border. A pixel globe (9 × 9 cells at 2 px; blue `#89b4fa` sea, green `#a6e3a1` land; grey when terminal-browser is missing), bold 10 px `WEB` in sky `#89dceb`, and the count of open browsers.
- **In Pixel HQ Plus**, the pane header draws the toolbar from this mod's shared state: globe, ◀ ▶ ⟳, title and URL, ◎ POINT, ● REC, ↗.

## How it behaves

- **`link.js` `handleLink`**:
  - Pass (system browser) when: not http(s), a sign-in host, a remote machine, or no terminal-browser.
  - Otherwise: start the bridge if needed.
    - A browser is already in this tab (from shared state `pixel-browser.state`) → `terminal-browser new-tab --browser <key> <url>`.
    - Else `pane.split {direction: "right", pane, argv: ["/bin/sh", "-c", "cd …; export TERMINAL_BROWSER_TERMINAL_SOCKET=…; exec terminal-browser <url>"]}`.
- **The pill copy** starts the bridge and every 3 s runs `node bridge.mjs --browsers <tool>`, mapping each browser to its Herdr terminal (by pane, else by tty), into shared state. Click → open a browser beside the focused pane.
- **Commands**:
  - `pixel-browser.open`;
  - `pixel-browser.point` (`hc keys <browser terminal> ctrl+g`);
  - `pixel-browser.record` (`ctrl+shift+r`).
- **The bridge's terminal API** (newline-delimited JSON over the socket): `hello`, `getCurrentPane`, `split` (→ `herdr-app do pane.split`), `listPanes`, `neighbor` (null), `sendText`, `pasteKey` (`hc keys ctrl+v`), `focusPane`.
  - `sendText`: save the clipboard, `pbcopy`, `pane.focus`, `terminal.paste`, restore. It never presses Enter.
  - `whereIs` retries 6 × 500 ms while a new pane registers.

## Built from

- **`mod.json`**: `place: "none"`, `link_handlers: [{kind: "url", pattern: "^https?://"}]`, palette entries for `.open`, `.point`, `.record`.
- **`link.js`**, **`main.js`** (`View`; Herdr `exec`, `run`, `hc`, `panes`, `shared`, `setShared`, `theme`, `nextCommand`, `checking`, `props`), **`shared.js`**: `tool()` finds terminal-browser in `~/.local/share/terminal-browser/bin`, Homebrew or PATH; `bridge()` starts and pings it; `opener()`; `isBrowser()`; the `STATE` key; `SOCKET`.
- **`bridge.mjs`**: Node standard library. Its socket and pid file are in `~/.local/state/pixel-browser/`. It exits after Herdr has been gone for a minute.
- **`globe.svg`**: the icon for Herdr's `programs.json` entry `terminal-browser`, if you add one.

## Watch out

- Herdr App terminals report `TERM_PROGRAM=ghostty` and set `HC_TERMINAL_ID`. terminal-browser's built-in Herdr support is for the TUI, so without the bridge its splits and ctrl+g drive the wrong app.
- A browser's pane is unknown for a moment after launch: retry, and map by tty as a fallback.
- Never press Enter in an agent's prompt: the person sends what was pointed at.
- `mod.open` takes no props: open a mod with props with `tab.new {mod, props}`.
- Sign-in pages need the real browser.

## Done when

- `herdr-app check` passes; `node bridge.mjs --ping` exits 0 after a browser opened.
- Cmd-click `https://example.com` in a terminal → a browser split opens beside it on that page. A second link opens as a tab of it.
- `terminal-browser ls --all --json` lists the browser, and `bridge.mjs --browsers` maps it to a Herdr terminal (`tN`).
- With ctrl+g on an element, the agent's prompt gets its context and nothing is sent.
- An mp4 URL plays.
