<h1 align="center">
  <img src=".github/images/banner.png" width="100%" alt="DAWXE">
</h1>

<p align="center">
  <strong>Terminals, AI agents and Git in one Windows workspace.</strong><br>
  Split your screen, hand off tasks between agents and reopen the whole layout tomorrow.
</p>

<p align="center">
  <a href="https://github.com/SasoGH/DAWXE.Releases/releases/latest"><img src=".github/images/download.png" width="266" alt="Download DAWXE for Windows"></a><br>
  Windows 10 &amp; 11 · x64 · <a href="LICENSE.txt">Free for personal, non-commercial use only</a>
</p>

[![DAWXE showing a trail guide in Explorer’s HTML preview, with the file tree, Git changes and two agent panes](.github/images/workspace.png)](.github/images/workspace.png)

## Why DAWXE

- **Build your own grid.** Launch 1–8 panes, then split them to fit up to 16 per tab. Mix PowerShell, Command Prompt and WSL. Zoom one pane or broadcast input to several.
- **Run an agent crew.** Enable **D-MCP** to let supported agents launch workers, hand off tasks and collect results. Press <kbd>Alt+A</kbd> to follow the crew across workspaces.
- **Switch between shell and Explorer.** Edit files, preview HTML and Markdown, compare Git changes and open a shell in the folder you’re browsing.
- **Keep remote jobs running.** Connect over SSH, transfer files with SFTP and reattach to remote tmux sessions after a disconnect.
- **[Reopen your workspace](.github/images/restore.png).** Restore tabs, pane sizes, folders, modes and focus. Save a single tab as a reusable session. Ordinary shells start fresh.
- **Dictate locally.** Use Whisper to speak into a terminal or editor.

## Screenshots

Captured in DAWXE with the Trailbook sample project and demo agent clients. Select a screenshot to enlarge it.

| Launcher | Agent dashboard |
| :---: | :---: |
| [![Setting up Explorer, Claude Code and Codex in three panes](.github/images/launcher.png)](.github/images/launcher.png) | [![A D-MCP crew with two reports in and one task still running](.github/images/handoff.png)](.github/images/handoff.png) |
| **8 terminals** | **16 terminals** |
| [![Eight terminal panes plotting trail elevations in two rows](.github/images/eight.png)](.github/images/eight.png) | [![Sixteen independent terminals in a four-by-four grid](.github/images/sixteen.png)](.github/images/sixteen.png) |

## Get started

1. Download `DAWXE_<version>_x64-setup.exe` from the [latest release](https://github.com/SasoGH/DAWXE.Releases/releases/latest) and run it for your Windows account.
2. Choose a local folder or SSH host, pick a layout and set each pane’s startup mode.
3. For D-MCP, install Claude Code, OpenAI Codex CLI, GitHub Copilot CLI, OpenCode CLI or Antigravity CLI separately. Subscriptions aren’t included. Agents can change files, so keep backups.

<details>
<summary>Windows SmartScreen, updates and uninstall</summary>

The installer has no publisher certificate yet. If SmartScreen shows *Windows protected your PC*, compare the file’s SHA-256 with the release page before choosing **More info → Run anyway**.

Updates install only when you choose. Uninstall through **Windows Settings → Apps**. Your workspaces and settings remain in `%APPDATA%\DAWXE` until you delete that folder.

</details>

## Privacy and licence

**No DAWXE account, analytics or telemetry.** DAWXE sends nothing to its author. Its only automatic connection is the startup update check. GitHub sees your IP address and DAWXE version. You can turn off **Check for updates at startup** in Settings. Agent providers have their own privacy policies.

[Personal, non-commercial use only](LICENSE.txt) on computers you own. No workplace, paid or organizational use. Linking here and winget or Scoop entries that download from here are welcome. Please don’t rehost DAWXE, sell it or distribute modified builds.

## Support

[Report a bug](https://github.com/SasoGH/DAWXE.Releases/issues/new?template=bug.yml) without logs, paths, host names, user names or tokens. **Report security issues privately** through **Security → Report a vulnerability** or [dawxe.si@gmail.com](mailto:dawxe.si@gmail.com).

---

Claude Code, OpenAI, Codex, GitHub Copilot, Gemini, Antigravity, xAI, Grok, OpenCode, Kilo, Kimi, Hermes and Microsoft Edge WebView2 are trademarks of their respective owners. DAWXE is not affiliated with, endorsed by or sponsored by any of them.

© 2026 Sašo Z.
