# Agents

Track AI coding assistants with version detection, GitHub integration, styled changelogs, and live service health. The Agents tab shows a curated catalog; the CLI provides status tables, release browsers, and changelog viewers.

![Agents tab](https://raw.githubusercontent.com/reyamira/models/main/public/assets/agents-screenshot.png)

## Agent catalog

The built-in catalog tracks 11 AI coding assistants:

| Agent | Type | Repo |
|-------|------|------|
| Claude Code | CLI | anthropics/claude-code |
| Cursor | IDE | getcursor/cursor |
| Goose | CLI | block/goose |
| Zed | IDE | zed-industries/zed |
| Gemini CLI | CLI | google-gemini/gemini-cli |
| OpenCode | CLI | opencode-ai/opencode |
| Codex | CLI | openai/codex |
| Cline | IDE | cline/cline |
| Qwen Code | CLI | QwenLM/Qwen-Code |
| Kimi CLI | CLI | MoonshotAI/kimi-cli |
| OpenClaw | CLI | AbanteAI/openclaw |

You can customize which agents are tracked and add your own custom agents. See [[Configuration]] for details.

By default, new installations track four agents: Claude Code, Codex, Gemini CLI, and OpenCode.

## TUI

### Layout

The Agents tab uses a two-column layout:

| Column | Content |
|--------|---------|
| Left | Agent list with status indicators |
| Right | Detail panel (release metadata, service health, changelog) |

### Agent list

Each agent in the list shows:

- **Name** and agent type (CLI/IDE)
- **Installed version** (detected automatically) vs **latest version**
- **Update indicator** -- blue dot when an update is available
- **24h release indicator** -- marks agents with releases in the last 24 hours

### Detail panel

The detail panel shows:

- **Release metadata** -- latest version, release date, relative time, release frequency
- **GitHub data** -- stars, open issues, license
- **Service health** -- live operational status from the agent's backing provider (e.g., Claude Code shows Anthropic's status)
- **Changelog** -- styled markdown rendering of the latest release notes

### Filters and sort

| Key | Action |
|-----|--------|
| `s` | Cycle sort (name, updated, stars, status) |
| `1` | Toggle installed filter |
| `2` | Toggle CLI tools filter |
| `3` | Toggle open source filter |

### Changelog search

| Key | Action |
|-----|--------|
| `/` | Search agents and changelogs |
| `n` | Jump to next match |
| `N` | Jump to previous match |

Search matches are highlighted in the changelog with yellow background. Use `n`/`N` to jump between matches -- the detail panel scrolls automatically to each match.

### Actions

| Key | Action |
|-----|--------|
| `a` | Open tracked agents picker |
| `A` | Add a custom agent (name + `owner/repo`) |
| `u` | Update the selected agent |
| `U` | Update all agents with an available update |
| `x` | Cancel a running update (or dismiss a finished one) |
| `o` | Open agent docs in browser |
| `r` | Open GitHub repo in browser |
| `R` | Refresh GitHub data for all tracked agents |
| `c` | Copy agent name to clipboard |

Press `R` (capital -- lowercase `r` opens the repo) to re-fetch GitHub release data for all tracked agents. Requests are conditional (ETag-based), so unchanged repos are answered cheaply from the disk cache. Agents show the loading indicator while refreshing, and the status bar reports "Refreshing agents…".

### Add a custom agent

Press `A` to add an agent that isn't in the built-in catalog, without hand-editing your config file. A small form asks for two things:

- **Name** -- the display name.
- **Repo** -- the GitHub repository as `owner/name` (e.g. `vercel/eve`).

Press `Enter` to save (`Tab` switches fields, `Esc` cancels). The agent is added to your tracked list, its GitHub data is fetched, and it's written to `config.agents.custom` in `~/.config/models/config.toml` so it persists across launches. If the tool is installed and on your `PATH`, its version is detected automatically -- including on a later launch, so an agent installed *after* you add it still shows up as installed.

### Update agents

The Agents tab can run a tool's update for you, in the background, without leaving the TUI.

| Key | Action |
|-----|--------|
| `u` | Update the selected agent |
| `U` | Update every agent with an available update |
| `x` | Cancel a running update, or dismiss a finished one |

Both `u` and `U` open a **confirm modal** first (updates change your system; refresh only reads) that shows the exact command per agent and how the tool was detected -- e.g. `$ brew upgrade gemini-cli  (via Homebrew)`.

**The command is derived from how each tool was actually installed**, so it updates the copy you're running rather than guessing:

- **Package managers** -- npm, bun, pnpm, yarn, Homebrew, uv, pipx, cargo (e.g. a bun-installed tool updates with `bun add -g <pkg>@latest`).
- **System package managers** -- a tool installed via pacman/AUR, apt, or dnf is updated through that manager (e.g. `paru -S <pkg>` for an AUR package) rather than a self-updater that would fight your package database.
- **Custom agents** you added with `A` are updatable too, with no extra configuration -- the command is inferred from where the binary lives.

**Interactive updates.** Updaters that need a prompt or `sudo` (for example system-package updates) can't run headless. On the single-agent confirm modal, press `i` to run interactively: the TUI hands over the terminal, runs the updater with full input, then returns and re-detects the version. If a background update turns out to need input, press `x` to cancel it, then re-run with `u` -> `i`.

**Update all (`U`)** runs different package managers in parallel but serializes updates that share one (so two npm or two Homebrew updates don't collide). System-package/`sudo` updates are skipped by `U` -- run those individually with `u` -> `i`.

Output streams into the detail panel while an update runs, the status dot turns magenta, and the version re-detects on success (finished results clear on their own after a few seconds).

### Tracked agents picker

Press `a` to open the tracked agents picker. Use `Space` to toggle agents on/off, `Enter` to save, `Esc` to cancel. Your preferences are saved to `~/.config/models/config.toml`.

### Service health

Agents with a known backing provider show live service health in the detail panel. For example, Claude Code shows Anthropic's operational status, and Cursor shows its own status page data. Health indicators use the same icons as the [[Status]] tab:

- `●` Operational (green)
- `◐` Degraded (yellow)
- `✗` Outage (red)
- `◆` Maintenance (blue)

## CLI

![CLI agents status](https://vhs.charm.sh/vhs-3JwhOVCruq4LEnRSzJbCSY.gif)

The agents CLI can be invoked as `models agents <command>` or as a standalone `agents <command>` via a symlink (see [[Installation#setting-up-command-aliases]]).

### Status table

```bash
agents status
```

Shows a table of tracked agents with columns for:

- **Tool** -- agent name
- **24h** -- checkmark if released in the last 24 hours
- **Installed** -- detected local version (or em-dash if not found)
- **Latest** -- latest GitHub release version
- **Updated** -- relative time since last release
- **Freq.** -- estimated release frequency (e.g., "~1d", "~1w")
- **Status** -- live service health icon

Sorted by most recently updated.

### Release browser

![CLI agents browser](https://vhs.charm.sh/vhs-3xoeLkI184wswxshMOxMUE.gif)

```bash
agents claude              # By CLI binary name
agents claude-code         # By agent ID
agents claude --latest     # Jump to latest release
agents claude --version 1.0.170  # Specific version
agents claude --list       # List all versions
```

Opens an inline terminal picker with release list and changelog preview. Navigate with arrow keys. Press `Enter` to print the full changelog for the selected release.

### Other commands

```bash
agents latest              # Picker for releases from the last 24 hours
agents list-sources        # Interactive tracked-agent manager
agents claude --web        # Open GitHub releases in browser
```

## Version detection

`models` automatically detects installed agents by running version commands. Each agent in the catalog specifies:

- **cli_binary** -- the binary name to look for (e.g., `claude`, `cursor`)
- **version_command** -- command-line arguments to get the version (e.g., `["--version"]`)
- **version_regex** -- optional regex to extract the version string from output

Detection runs in the background at startup and doesn't block the UI.

Update availability is determined by semver comparison when possible, falling back to string equality.
