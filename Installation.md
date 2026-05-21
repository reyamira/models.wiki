# Installation

## Cargo (from crates.io)

Works on any platform with Rust installed.

```bash
cargo install modelsdev
```

Requires [Rust](https://www.rust-lang.org/tools/install) (stable). Install via [rustup](https://rustup.rs/) if you don't have it.

## Nix (flake)

Run the latest `main` flake directly from GitHub:

```bash
nix run github:reyamira/models
```

Install it into your profile:

```bash
nix profile install github:reyamira/models
```

To pin a release, include the tag:

```bash
nix run github:reyamira/models/v0.11.52
nix profile install github:reyamira/models/v0.11.52
```

The flake is available from GitHub tags. It is not currently published to FlakeHub or nixpkgs.

## Homebrew (macOS/Linux)

```bash
brew install models
```

`models` is in Homebrew core -- updates land through `homebrew-core` bump PRs.

> **Migrating from the tap?** Run `brew untap arimxyer/tap` to remove the old tap. Updates now come through Homebrew core and may take a bit longer to land after a release.

## Scoop (Windows)

```powershell
scoop install extras/models
```

Scoop Extras handles updates automatically.

> **Migrating from the custom bucket?** Run `scoop bucket rm arimxyer` to remove the old bucket.

## Arch Linux (AUR)

```bash
paru -S models-bin   # or: yay -S models-bin
```

Maintained by [@Dominiquini](https://aur.archlinux.org/packages/models-bin). Updated automatically by the release workflow.

## Debian / Ubuntu

Download the `.deb` from [GitHub Releases](https://github.com/reyamira/models/releases) and install:

```bash
# amd64
sudo dpkg -i modelsdev_*_amd64.deb

# arm64
sudo dpkg -i modelsdev_*_arm64.deb
```

## Fedora / RHEL

Download the `.rpm` from [GitHub Releases](https://github.com/reyamira/models/releases) and install:

```bash
# x86_64
sudo rpm -i modelsdev-*.x86_64.rpm

# aarch64
sudo rpm -i modelsdev-*.aarch64.rpm
```

## Pre-built binaries

Download the latest release for your platform from [GitHub Releases](https://github.com/reyamira/models/releases). Available targets:

| Platform | Target |
|----------|--------|
| Linux (x86_64) | `x86_64-unknown-linux-gnu` |
| Linux (ARM64) | `aarch64-unknown-linux-gnu` |
| macOS (Intel) | `x86_64-apple-darwin` |
| macOS (Apple Silicon) | `aarch64-apple-darwin` |
| Windows (x86_64) | `x86_64-pc-windows-msvc` |

## Build from source

```bash
git clone https://github.com/reyamira/models
cd models
cargo build --release
./target/release/models
```

## Verifying downloads

Each GitHub Release includes a `SHA256SUMS` file. After downloading a binary, `.deb`, or `.rpm`:

```bash
# Download SHA256SUMS from the same release
sha256sum -c SHA256SUMS --ignore-missing
```

## Setting up command aliases

`models` supports standalone `agents`, `benchmarks`, and `mstatus` commands via symlinks. This lets you type `agents status` instead of `models agents status`.

```bash
mkdir -p ~/.local/bin
ln -s $(which models) ~/.local/bin/agents
ln -s $(which models) ~/.local/bin/benchmarks
ln -s $(which models) ~/.local/bin/mstatus
```

You can also use `models link` to create all three symlinks automatically. Alias names are configurable via the `[aliases]` section in your config file (see [[Configuration]]).

Make sure `~/.local/bin` is in your `PATH`:

- **bash/zsh**: Add `export PATH="$HOME/.local/bin:$PATH"` to your shell config
- **fish**: Run `fish_add_path ~/.local/bin`

## Shell completions

Generate completions for your shell:

```bash
models completions bash    # bash
models completions fish    # fish
models completions zsh     # zsh
```

Follow your shell's instructions for installing completion files. For example, with fish:

```bash
models completions fish > ~/.config/fish/completions/models.fish
```
