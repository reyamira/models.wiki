# Contributing

Contributions are welcome! This page covers everything you need to get started.

## Prerequisites

- [Rust](https://www.rust-lang.org/tools/install) (stable) -- install via [rustup](https://rustup.rs/)
- [mise](https://mise.jdx.dev/) (optional, recommended) -- task runner that wraps cargo commands
- [Nix](https://nixos.org/download/) (optional) -- for validating the flake build locally
- Git

## Getting started

```bash
git clone https://github.com/reyamira/models
cd models
cargo build
cargo run
```

If you have mise installed:

```bash
mise run build
mise run run
```

## Running checks

Run these before every PR:

```bash
# With mise (recommended)
mise run fmt && mise run clippy && mise run test

# Without mise
cargo fmt && cargo clippy -- -D warnings && cargo test
```

All three must pass. CI enforces the same checks on pull requests.

If your change touches `flake.nix`, `flake.lock`, packaging, or release/install behavior, also run:

```bash
nix build .
nix flake check
```

## Code conventions

- **Clippy** runs with `-D warnings` -- all warnings are errors
- **No `eprintln!` in TUI code** -- stderr output corrupts ratatui's alternate screen buffer. Use `Message` variants or status bar updates instead. `eprintln!` is fine in CLI-only code paths.
- **Enum-based message passing** -- the TUI uses an Elm-architecture pattern with a `Message` enum. No callbacks.
- **New `BenchmarkEntry` fields** must use `#[serde(default)]`
- **Commit `Cargo.lock`** alongside `Cargo.toml` when changing dependencies or the version

## Adding a new agent

The easiest way to contribute is by adding a new AI coding agent to the catalog. This requires no Rust knowledge or build tools.

Edit [`data/agents.json`](https://github.com/reyamira/models/blob/main/data/agents.json) and add an entry following this format:

```json
{
  "my-agent": {
    "name": "My Agent",
    "repo": "owner/repo",
    "categories": ["cli"],
    "installation_method": "cli",
    "pricing": {
      "model": "usage",
      "free_tier": false,
      "usage_notes": "Pay per token"
    },
    "supported_providers": ["openai"],
    "platform_support": ["macos", "linux", "windows"],
    "open_source": true,
    "cli_binary": "my-agent",
    "version_command": ["--version"],
    "version_regex": "([0-9]+\\.[0-9]+\\.[0-9]+)",
    "config_files": [],
    "homepage": "https://example.com",
    "docs": "https://docs.example.com"
  }
}
```

Key fields:

| Field | Description |
|-------|-------------|
| `name` | Display name |
| `repo` | GitHub repo in `owner/repo` format |
| `categories` | `["cli"]`, `["ide"]`, or both |
| `cli_binary` | Binary name for version detection |
| `version_command` | Args to get version (e.g., `["--version"]`) |
| `version_regex` | Regex to extract version from command output |
| `open_source` | Whether the source code is publicly available |

## Data directory

- **`data/agents.json`** -- curated agent catalog. Contributions welcome!
- **`data/benchmarks.json`** -- auto-generated from the Artificial Analysis API every 30 minutes. Do not edit manually.

## Pull requests

- Branch from `main` and keep changes focused
- Reference related issues in your PR description
- CI runs format checking, clippy, tests, and Nix build/flake checks on every PR. Rust CI skips doc-only changes; the Nix workflow still validates pushes and pull requests.

## Reporting issues

When opening an issue, please include:

- Steps to reproduce the problem
- Expected vs actual behavior
- Your environment (OS, terminal, Rust version)

## Architecture reference

For detailed architecture documentation, key file locations, async patterns, and module structure, see the [[Architecture]] page.

## Code of Conduct

This project follows the [Contributor Covenant Code of Conduct](https://github.com/reyamira/models/blob/main/CODE_OF_CONDUCT.md). By participating, you are expected to uphold this code.
