<h1 align="center">URIT</h1>

<p align="center">
  Shells and AI agents in one window.<br>
  <a href="https://urit.uregant.com">Website</a> ·
  <a href="https://urit.uregant.com/download/">Download</a> ·
  <a href="https://urit.uregant.com/docs/">Docs</a> ·
  <a href="https://github.com/abdulmahdi3/URIT/releases">Releases</a>
</p>

<p align="center">
  <a href="https://github.com/abdulmahdi3/URIT/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/abdulmahdi3/URIT?label=latest&color=d9a441"></a>
  <img alt="Windows 10 and 11" src="https://img.shields.io/badge/Windows-10%20%7C%2011-2b2b2e">
  <a href="https://github.com/abdulmahdi3/URIT/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/abdulmahdi3/URIT/total?color=2b2b2e"></a>
</p>

<p align="center"><img src="docs/urit.png" alt="URIT: agents and shells on the left, a chat with Uregant on the right" width="900"></p>

URIT is a desktop app for working with AI agents and your shells side by side.
You describe what you want done; an agent runs the commands, edits the files
and drives the browser on your own computer, and asks before anything that
matters.

- **Agents you already use.** Uregant (URIT's own agent, on any model), Claude,
  ChatGPT (Codex), Gemini, OpenCode and others, each in its own chat.
- **Real shells.** PowerShell, Command Prompt, Git Bash, WSL and SSH, in the
  same window, with the commands you ran kept.
- **Your choice of model.** Free models, your own API keys, or models running on
  your computer.
- **You stay in charge.** Three modes, from "ask me first" to "full auto"; a
  list of every step an agent took, with its output.
- **A Dashboard** for the sites, servers and checks you care about, which the
  agent can read and change when you ask.

This repository holds URIT's installers and the files the app reads to update
itself. The source is not public.

## Download

| System | Version | File |
|---|---|---|
| **Windows 10 and 11 (x64)** | URIT 2 | [`URIT-2.0.0-x64-setup.exe`](https://github.com/abdulmahdi3/URIT/releases/latest) |
| macOS (Apple silicon, Intel) | URIT 1.0.4 | [Apple silicon](https://github.com/abdulmahdi3/URIT/releases/download/v1.0.4/URIT-1.0.4-arm64-mac.zip) · [Intel](https://github.com/abdulmahdi3/URIT/releases/download/v1.0.4/URIT-1.0.4-mac.zip) |
| Linux (x86_64) | URIT 1.0.5 | [AppImage](https://github.com/abdulmahdi3/URIT/releases/download/v1.0.5/URIT-1.0.5-x86_64.AppImage) · [.deb](https://github.com/abdulmahdi3/URIT/releases/download/v1.0.5/urterminal_1.0.5_amd64.deb) |

URIT 2 is the app rebuilt on a new engine (Rust, with the system's own web
view): it uses less memory, takes a fifth of the space on disk (92 MB instead of
514), and its installer is 25 MB instead of 145. It is out for Windows first. macOS and Linux have URIT 1 until
their URIT 2 is ready.

### Install on Windows

1. Download the installer from the [latest release](https://github.com/abdulmahdi3/URIT/releases/latest) and run it.
2. The build is not code-signed yet, so Windows SmartScreen may ask: choose
   **More info**, then **Run anyway**.
3. URIT installs for your user only (no administrator rights) and adds itself
   to the Start menu and the desktop.

It needs Microsoft's WebView2, which Windows 11 has and the installer fetches
on Windows 10.

### Coming from URIT 1

URIT 1 on Windows offers URIT 2 as its own update: **Restart to update**, or
close URIT 1, and URIT 2 takes its place. You can also run the URIT 2 installer
yourself; it offers to remove URIT 1. Either way, the first time URIT 2 starts
it brings over what URIT 1 kept on your computer: chats, workspaces, settings,
API keys, your account sign-in, memories, skills and the archive.

- Nothing in URIT 1's own folder (`%APPDATA%\urterminal`) is changed or
  removed. Once you are settled you can delete it to free the space.
- Websites you were signed in to in URIT's browser panel will ask you to sign
  in once more.

## Updates

URIT 2 updates itself from this repository:

1. A few seconds after it starts, and every four hours while it is open, the
   app reads [`latest.json`](https://github.com/abdulmahdi3/URIT/releases/latest/download/latest.json)
   from the latest release.
2. A newer version is downloaded in the background, and its signature is
   checked against a key built into the app. A file that was not signed by
   URIT's release key is refused.
3. A card at the bottom of the window says it is ready. **Restart to update**
   installs it; **Later** keeps it for the next time you close URIT.

You can also look for one yourself in Settings › About.

Each release lists the SHA-256 of its installer, to check a download by hand:

```powershell
Get-FileHash .\URIT-2.0.0-x64-setup.exe -Algorithm SHA256
```

## What is in this repository

| Path | What it is |
|---|---|
| [Releases](https://github.com/abdulmahdi3/URIT/releases) | The installers, their signatures, and the update files (`latest.json` for URIT 2; `latest.yml`, `latest-mac.yml` and `latest-linux.yml` for URIT 1). |
| [`resources/skills-hub.json`](resources/skills-hub.json) | The list of skills URIT's skill store offers. |
| [`resources/uregant-catalog.json`](resources/uregant-catalog.json) | The list of local models URIT can set up for you. |
| [`CHANGELOG.md`](CHANGELOG.md) | What changed in each version. |
| [`RELEASING.md`](RELEASING.md) | What a release here must contain, and why. |

## Help and feedback

- **A problem or an idea:** [open an issue](https://github.com/abdulmahdi3/URIT/issues/new/choose).
  Say which version (Settings › About) and what you did just before.
- **A security problem:** please do not open a public issue; see
  [SECURITY.md](SECURITY.md).
- **Guides:** [urit.uregant.com/docs](https://urit.uregant.com/docs/).

---

URIT was called URterminal before version 1.0. © 2026 [Uregant](https://uregant.com).
