# Commands

## Sync & Restore

| Command | Description |
|---------|-------------|
| `synx` | Sync dotfiles to remote — copies configs to repo, commits, and pushes |
| `synx -r` / `--restore` | Pull latest from remote and restore dotfiles to `~/.config` |
| `synx -n` / `--dry-run` | Preview what sync or restore would do, without touching any files |

Dry-run works with both sync and restore:

```bash
synx -n          # Preview sync
synx -r -n       # Preview restore
```

## Status & Diagnostics

| Command | Description |
|---------|-------------|
| `synx -s` / `--status` | Compare live `~/.config` files against last sync, shows modified/new/deleted |
| `synx --remote-diff` | Fetch from remote and show a full git diff of local vs remote |
| `synx --doctor` | Run health checks — see [[Doctor]] |
| `synx --history` | Show the last 20 git commits in the dotfiles repo |

## Target Management

| Command | Description |
|---------|-------------|
| `synx --add <name>` | Start tracking a `~/.config/<name>` directory |
| `synx --remove <name>` | Stop tracking a directory |
| `synx --exclude <path>` | Exclude a file pattern from syncing (and remove matching files from repo) |
| `synx --list` | List all tracked dotfiles and available untracked ones |
| `synx --rollback <n>` | Reset the dotfiles repo by n commits, force push, and restore |

## Profiles

| Command | Description |
|---------|-------------|
| `synx --profile <name>` | Apply a named profile — see [[Profiles]] |
| `synx --profile-list` | List available profiles, shows active one |
| `synx --profile-create <name>` | Create a new empty profile directory |
| `synx --profile-delete <name>` | Delete a profile |

## Bootstrap

| Command | Description |
|---------|-------------|
| `synx --bootstrap-setup` | Interactive wizard to create a bootstrap config |
| `synx --bootstrap <url>` | Clone a dotfiles repo and bootstrap from its config |

See [[Bootstrap]] for full details.

## Modifiers

These flags modify the behavior of other commands:

| Flag | Effect |
|------|--------|
| `-m` / `--machine` | Target machine-specific config instead of shared base |
| `--yes` | Skip per-step confirmations during bootstrap |

### Machine flag examples

```bash
synx --add waybar -m          # Track waybar on this machine only
synx --exclude "hypr/monitors.conf" -m   # Exclude on this machine
synx --remove kitty -m        # Remove from this machine's targets
```
