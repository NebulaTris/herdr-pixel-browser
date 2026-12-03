<div align="center">

# 🌐 Pixel Browser

**Open your agents' links in a real browser, inside Herdr.**

<img alt="Herdr: mod" src="https://img.shields.io/badge/Herdr-mod-cba6f7?style=flat-square&labelColor=1e1e2e"> <img alt="macOS: ✓" src="https://img.shields.io/badge/macOS-✓-89b4fa?style=flat-square&labelColor=1e1e2e"> <img alt="needs: terminal-browser" src="https://img.shields.io/badge/needs-terminal--browser-89b4fa?style=flat-square&labelColor=1e1e2e"> <img alt="video: plays" src="https://img.shields.io/badge/video-plays-a6e3a1?style=flat-square&labelColor=1e1e2e"> <img alt="license: MIT" src="https://img.shields.io/badge/license-MIT-f9e2af?style=flat-square&labelColor=1e1e2e">

<img src="preview.png" alt="Pixel Browser" width="820">

<sub>The toolbar shown (◀ ▶ ⟳, POINT, REC) comes from the Pixel HQ Plus layout's pane headers. On its own you get the links, the commands and the bridge.</sub>

</div>

Cmd-click a link an agent printed (a dev server, a PR, a preview deploy, docs, a video) and it opens in [terminal-browser](https://terminal-browser.com) beside the pane. **Point** at something on the page and your agent gets it as context. You never leave the terminal.

## ✨ What you get

| | | |
|---|---|---|
| 🖱️ | **Cmd-click opens beside** | A split to the right, or a new tab of the browser already in that tab. |
| 🎯 | **Point for context** | Pick an element; its HTML and place go into your agent's prompt. Nothing is sent until you press Enter. |
| ⏺️ | **Record** | Record the page for your agent. |
| 🎬 | **Real web** | A real Chromium: video, logins in the page, devtools-grade rendering. |
| 🌉 | **A bridge for the App** | terminal-browser knows the Herdr TUI, not the App; `bridge.mjs` teaches it Herdr's panes so its agent features work. |
| 🔐 | **Sign-ins stay safe** | Google, Microsoft, GitHub, Atlassian, Okta and Apple sign-ins still open in your normal browser. |

**Optional, for agents:** so an agent's own `terminal-browser` calls drive Herdr, add this to `~/.zshrc`:

```sh
[ -n "$HC_TERMINAL_ID" ] && export TERMINAL_BROWSER_TERMINAL_SOCKET="$HOME/.local/state/pixel-browser/terminal.sock"
```

## 🚀 Install

**One command** (macOS, with [Herdr App](https://herdr.dev) installed):

```sh
curl -fsSL https://raw.githubusercontent.com/NebulaTris/herdr-pixel-browser/main/install.sh | sh
```

It copies `mods/pixel-browser` into Herdr, then checks it. No restart: Herdr picks it up live. Running it again updates (your old copy is backed up). [Read the script](install.sh) first if you like.

<details>
<summary><b>Other ways</b></summary>

**Ask your Herdr agent:**

> Add the Herdr mod at https://github.com/NebulaTris/herdr-pixel-browser. Read every file first, keep my existing mods and keys, and check it.

**By hand:**

```sh
git clone https://github.com/NebulaTris/herdr-pixel-browser
cp -R herdr-pixel-browser/mods/pixel-browser ~/.config/herdr-app/mods/
herdr-app check ~/.config/herdr-app/mods/pixel-browser
```

</details>

### Needs

- [Herdr App](https://herdr.dev) on macOS
- [terminal-browser](https://terminal-browser.com): `brew install terminal-browser`
- Node (terminal-browser needs it too)

## 🎮 Use

| Do | What happens |
|---|---|
| Cmd-click a link | open it beside the pane |
| ctrl+g (in the browser) | point at an element for your agent |
| ctrl+shift+r | record the page |
| palette: Browser… | open, point, record (with the WEB pill in your layout) |

## 🔒 What it runs

Runs `terminal-browser` for the link you clicked, and `node bridge.mjs`: a socket at `~/.local/state/pixel-browser/terminal.sock` (0600, in a 0700 folder) only you can reach, which quits a minute after Herdr does. It uses `herdr-app do` for panes, `hc keys` to press keys in a terminal (ctrl+g and ctrl+shift+r in a browser when you pick Point or Record, ctrl+v when terminal-browser pastes into an agent), and `pbcopy` to paste into an agent (your clipboard is put back). It never presses Enter for you.

## 🧰 Troubleshooting

| If… | Then… |
|---|---|
| Links still open in my normal browser | Is `terminal-browser` installed? Sign-in pages always go to your browser on purpose. |
| ctrl+g sends to the wrong app | Add the `~/.zshrc` line under **Install** and open a new terminal, so the agent's own `terminal-browser` calls use the bridge. |
| I want the WEB pill and palette commands | Add `{"mod": "pixel-browser", "props": {"part": "status"}, "size": {"px": 72}}` to a row of your layout. |

## 🗑️ Uninstall

```sh
curl -fsSL https://raw.githubusercontent.com/NebulaTris/herdr-pixel-browser/main/install.sh | sh -s -- --uninstall
```

Moves the mod to `~/.config/herdr-app/backup-mods/` (nothing is deleted) and unbinds only the keys it added.

## 🧩 The family

Small mods that work alone and better together. They come from [Pixel HQ Plus](https://github.com/NebulaTris/herdr-pixel-hq-plus), a pixel-art office layout for Herdr with all of them (27 mods).

| | Mod | What it does |
|---|---|---|
| 🔎 | [**Agent Threads**](https://github.com/NebulaTris/herdr-agent-threads) | Spotlight for every coding agent's conversations, inside Herdr. |
| 🏢 | [**Harness HQ**](https://github.com/NebulaTris/herdr-harness-hq) | Every coding-agent harness, as a pixel pet at its desk. |
| 🌐 | **Pixel Browser** (you're here) | Open your agents' links in a real browser, inside Herdr. |
| 🐕 | [**Dispatch**](https://github.com/NebulaTris/herdr-dispatch) | Who's stuck, and why. Plus tasks by voice or text. |
| 🎙️ | [**Voice**](https://github.com/NebulaTris/herdr-voice) | Talk to any CLI agent in Herdr. Local Whisper, one key. |

## 🛠️ For contributors

[`RECIPE.md`](RECIPE.md) is the full brief: what it looks like, how it behaves, what it's built from and what to watch out for. Another agent can rebuild the mod from it.

## 🙏 Credits

[terminal-browser](https://github.com/zenbu-labs/terminal-browser) is zenbu-labs'. Made by [@NebulaTris](https://github.com/NebulaTris) with Claude. MIT licensed.
