<h1 align="center">
  <img src=".github/images/banner.png" width="100%" alt="DAWXE">
</h1>

<p align="center">
  <strong>AI coding agents, terminals and Git in one Windows workspace.</strong><br>
  Launch Claude Code beside Codex, hand off a review and inspect the diff.
</p>

<p align="center">
  <a href="https://github.com/SasoGH/DAWXE.Releases/releases/latest"><img src=".github/images/download.png" width="266" alt="Download DAWXE for Windows"></a><br>
  Windows 10 &amp; 11 · x64 · <a href="LICENSE.txt">Free for personal, non-commercial use only</a><br>
  Or <a href="https://get.dawxe.workers.dev/">try the demos in your browser</a> on the DAWXE website.
</p>

[![DAWXE showing a trail guide in Explorer’s HTML preview, with the file tree, Git changes and two agent panes](.github/images/workspace.png)](.github/images/workspace.png)

*Captured in DAWXE with the Trailbook sample project and demo CLIs. Select a screenshot to enlarge it.*

## Terminals, files and saved workspaces

- **Build your own grid.** Launch 1–8 panes, then split them to fit up to 16 per tab. Mix PowerShell, Command Prompt and WSL. Zoom one pane or broadcast input to several.
- **Switch between shell and Explorer.** Edit files, preview HTML and Markdown, compare Git changes and open a shell in the folder you’re browsing.
- **Keep remote jobs running.** Connect over SSH, transfer files with SFTP and reattach to remote tmux sessions after a disconnect.
- **[Reopen your workspace](.github/images/restore.png).** Restore tabs, pane sizes, folders, modes and focus. Save a single tab as a reusable session. Ordinary shells start fresh.
- **Resume a conversation.** When you reopen a workspace, DAWXE can resume chats it recognizes in Claude Code, Codex, Antigravity CLI and Pi. Turn on **Settings → Agents → Resume agent conversations on restore** (experimental).
- **Dictate locally.** Use Whisper to speak into a terminal or editor.

| Launcher | 8 terminals |
| :---: | :---: |
| [![Setting up Explorer, Claude Code and Codex in three panes](.github/images/launcher.png)](.github/images/launcher.png) | [![Eight terminal panes plotting trail elevations in two rows](.github/images/eight.png)](.github/images/eight.png) |

## Launch and switch agent CLIs

Choose an agent under **Startup** for each pane on Windows, in WSL or over SSH. Open **Agent availability** to check versions, find install instructions or update several CLIs at once.

- **Six CLIs can use DAWXE tools (D-MCP)** — Claude Code, OpenAI Codex CLI, OpenCode CLI, Antigravity CLI, GitHub Copilot CLI and Pi (v1.3.2+).
- **Also supported** — Grok Build (xAI), Hermes Agent, Kilo CLI and Kimi Code CLI.

| Agent availability | Quick relaunch |
| :---: | :---: |
| <a href=".github/images/agent-availability.png"><img src=".github/images/agent-availability.png" width="430" alt="Ten agent CLIs in PowerShell, with MCP badges on the six that support DAWXE tools"></a> | <a href=".github/images/agent-relaunch.png"><img src=".github/images/agent-relaunch.png" width="430" alt="Relaunch menu in a Claude Code pane with the D-MCP shortcut highlighted for Codex"></a> |

**Switch agents in place.** Open **Relaunch** in the pane header and select **›** beside a shell. Click an agent’s name to replace the current run with a fresh chat, or **↑** to update and start it. Click the shell name to return to a plain terminal.

In this menu, **A** starts the agent in Auto mode. **D-MCP** starts it with DAWXE tools and turns on Auto mode where available. In the launcher you can choose D-MCP and Auto mode separately.

## Hand off a review with D-MCP

Launch Claude Code with **Agent options → D-MCP** to connect DAWXE’s Model Context Protocol (MCP) tools for that run. With Codex installed on the same machine, Claude can hand it a review and collect the findings.

> Open a Codex pane to check how `trails.mjs` calculates elevation gain. If it counts downhill sections, fix the bug and ask Codex to review the fix.

Claude can send the follow-up to the same Codex conversation. The 31 tools in DAWXE 1.3.2 also let agents split panes, save layouts and show Git diffs in Explorer.

Press <kbd>Alt+A</kbd> to open the **Agent dashboard**. Track assignments across workspaces, jump to an agent’s pane or dock the dashboard to watch reports come in.

[![The Trailbook crew in the Agent dashboard. Claude Code is waiting for one of three reports.](.github/images/handoff.png)](.github/images/handoff.png)

## Get started

1. Download `DAWXE_<version>_x64-setup.exe` from the [latest release](https://github.com/SasoGH/DAWXE.Releases/releases/latest) and run it for your Windows account.
2. Choose a local folder or SSH host, pick a layout and set each pane’s startup mode.
3. To use agents, install your preferred CLIs separately and sign in with your own accounts. Subscriptions aren’t included. Agents can change or delete files, so keep backups.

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

Claude Code, OpenAI, Codex, GitHub Copilot, Gemini, Antigravity, xAI, Grok, OpenCode, Pi, Kilo, Kimi, Hermes and Microsoft Edge WebView2 are trademarks of their respective owners. DAWXE is not affiliated with, endorsed by or sponsored by any of them.

© 2026 Sašo Z.
