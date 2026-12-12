<h1 align="center">
  <img src=".github/images/workspace.png" width="100%" alt="DAWXE illustrated workspace with Codex, a PowerShell test run and a photo open in File Explorer">
</h1>

<p align="center">
  <strong>Your terminals, AI agents and Git, side by side.</strong><br>
  DAWXE brings local and SSH sessions into one Windows workspace.<br>
  Let agents hand off tasks between panes. Save the layout for tomorrow.
</p>

<p align="center">
  <a href="https://github.com/JSstudent/DAWXE.Releases/releases/latest"><img src=".github/images/download.png" width="266" alt="Download DAWXE for Windows"></a><br>
  Windows 10 &amp; 11 · x64 · <a href="LICENSE.txt">Free for personal, non-commercial use only</a>
</p>

<p align="center">
  <a href="#agent-crews">Agent crews</a> ·
  <a href="#save-and-restore">Save and restore</a> ·
  <a href="#pane-modes">Pane modes</a> ·
  <a href="#installation">Installation</a> ·
  <a href="#privacy-and-licence">Privacy and licence</a>
</p>

## Agent crews

> Add arrow keys to my photo gallery. Ask Claude Code to review the change, then fix any issues it finds.

Enable **D-MCP** when launching Codex. It can open a pane for Claude Code, send it the review task and collect the findings. Ask for another pass in the same conversation without copying messages between terminals.

![Codex asks Claude Code to review gallery.js. Claude Code flags an edge case involving empty albums.](.github/images/handoff.png)

DAWXE gives supported agents **27 Model Context Protocol tools** on Windows, WSL and SSH. They can split panes, launch other agents, exchange tasks and save layouts. You choose which launches get D-MCP.

Open the **Agent dashboard** with <kbd>Alt+A</kbd>. See who’s working across all workspaces, follow task assignments in the crew tree and jump to any agent’s pane. Dock it to keep an eye on progress.

**D-MCP supports** Claude Code, OpenAI Codex CLI, GitHub Copilot CLI, OpenCode CLI and Antigravity CLI. DAWXE also launches Grok Build, Hermes Agent, Kilo CLI and Kimi Code CLI.

Install your own CLIs and sign in with your accounts. Subscriptions aren’t included. Agents can change or delete files, so keep backups.

## Save and restore

Keep the gallery, code review and home server in separate tabs. Choose **Save and Close**. When you reopen the workspace, DAWXE restores the tab order, pane sizes, folders, modes, focus and zoom. Autosave tracks layout changes between saves.

![The Afterglow workspace has three saved tabs. Gallery pairs Codex and PowerShell with Explorer, Review pairs Claude Code with Git, and Home server pairs SSH and tmux with remote files.](.github/images/restore.png)

- **Reuse one tab** by saving it as a named session. Open it in another workspace for a fresh start with the same layout.
- **Keep remote jobs running** in tmux over SSH. DAWXE can reattach when you return. Ordinary shells start fresh, and terminal scrollback isn’t saved.
- **Resume a conversation** with Claude Code, Codex or Antigravity CLI when DAWXE can identify it. Enable the experimental **Settings → Agents → Resume agent conversations on restore** option.

## Pane modes

Launch **1–8 panes** in a grid, columns or rows. Drag dividers, swap panes or duplicate a setup. Grow a tab to **16 panes** or spread projects across up to **eight workspace windows**.

| Mode | What you can do |
| --- | --- |
| **Terminal** | Pick PowerShell, Command Prompt or WSL. Start a shell, run a command or launch an agent in each pane. |
| **SSH** | Open several terminals over one connection. Browse and transfer remote files with SFTP. |
| **Explorer** | Switch a terminal to its folder view. Edit files, preview Markdown, HTML and images, then start a new shell in the current folder. |
| **Git** | Compare changes side by side, browse history and create branches in Explorer, locally or over SSH. |

Zoom a pane with <kbd>Ctrl+Shift+Enter</kbd> and press again to return to the grid. Search output with <kbd>Ctrl+Shift+F</kbd>. To type in several terminals at once, use **Broadcast**. <kbd>Ctrl+Shift+B</kbd> selects all eligible terminals in the tab.

To dictate, turn on **Settings → Voice** and download a Whisper model. Dictation runs on your PC and works in terminals and the file editor.

## Installation

1. Download `DAWXE_<version>_x64-setup.exe` from the [latest release](https://github.com/JSstudent/DAWXE.Releases/releases/latest).
2. Run setup for your Windows account. The installer has no publisher certificate yet. If SmartScreen shows *Windows protected your PC*, compare the file’s SHA-256 with the release page before choosing **More info → Run anyway**.
3. Launch DAWXE, choose a local folder or SSH host and pick a layout. A shell and File Explorer make a good first pair.

**Updates** install only when you choose. To uninstall, use **Windows Settings → Apps**. Your settings and workspaces stay in `%APPDATA%\DAWXE` until you delete that folder.

## Privacy and licence

**No DAWXE account, analytics or telemetry.** DAWXE sends nothing to its author. The startup update check is its only automatic connection. GitHub sees your IP address and DAWXE version. You can turn off **Check for updates at startup** in Settings. You initiate SSH connections, agent sessions and voice model downloads. Agent providers have their own privacy policies.

DAWXE is [free for personal, non-commercial use only](LICENSE.txt) on computers you own. The licence excludes workplace use, paid work and use by or for any business or organization. You may link here or publish a winget or Scoop entry that downloads the original installer from here. Please don’t rehost DAWXE, sell it or distribute modified builds.

## Bugs and security

- [Report a bug](https://github.com/JSstudent/DAWXE.Releases/issues/new?template=bug.yml). Issues are public. Leave out logs, paths, host names, user names and tokens.
- **Report security problems privately** through **Security → Report a vulnerability** or email [dawxe.si@gmail.com](mailto:dawxe.si@gmail.com). Never post them in an issue.

DAWXE is made by one person. Help is best effort.

---

Claude Code, OpenAI, Codex, GitHub Copilot, Gemini, Antigravity, xAI, Grok, OpenCode, Kilo, Kimi, Hermes and Microsoft Edge WebView2 are trademarks of their respective owners. DAWXE is not affiliated with, endorsed by or sponsored by any of them.

© 2026 Sašo Z.
