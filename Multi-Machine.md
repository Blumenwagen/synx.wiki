# Multi-Machine Setup

Synx auto-detects your hostname and supports per-machine config overrides, so you can track different dotfiles on different machines while sharing a single git repo.

## How It Works

```
~/.config/synx/
├── synx.conf              # Base targets (shared across machines)
├── synx.conf.desktop      # Targets for hostname "desktop" (replaces base)
├── synx.conf.laptop       # Targets for hostname "laptop" (replaces base)
├── exclude.conf           # Base excludes (shared)
├── exclude.conf.desktop   # Extra excludes for "desktop" (appended)
└── exclude.conf.laptop    # Extra excludes for "laptop" (appended)
```

### Targets (replace)

A machine-specific targets file **replaces** the base entirely. If `synx.conf.desktop` exists on a machine with hostname `desktop`, synx uses that file instead of `synx.conf`.

### Excludes (append)

A machine-specific excludes file is **appended** to the base. So shared excludes always apply, plus machine-specific ones on top.

## Setting Up

### Check your hostname

Your hostname is shown in the synx UI header:

```
╭──────────────────────────────╮
│ 🚀 SYNX - Dotfile Sync (arch) │
╰──────────────────────────────╯
```

Or check it with: `hostname`

### Add machine-specific targets

Use the `-m` flag to target the current machine's config:

```bash
synx --add waybar -m       # Track waybar on this machine only
synx --remove kitty -m     # Remove from this machine's targets
```

This creates/modifies `synx.conf.<hostname>` instead of the base `synx.conf`.

### Add machine-specific excludes

```bash
synx --exclude "hypr/monitors.conf" -m   # Exclude on this machine only
```

This creates/modifies `exclude.conf.<hostname>`.

### View machine info

```bash
synx --list     # Shows which targets are machine-only
synx --doctor   # Shows machine config status
```

`--list` annotates machine-specific targets:

```
TRACKED DOTFILES:
  ✓ hypr
  ✓ foot
  ✓ waybar (desktop only)    ← only in machine-specific config
```

## Example: Desktop vs Laptop

**Desktop** has a different monitor layout and tracks waybar:

```bash
# On desktop (hostname: desktop)
synx --add waybar -m
synx --exclude "hypr/monitors.conf" -m
```

**Laptop** doesn't need waybar but has its own monitor config:

```bash
# On laptop (hostname: laptop)  
synx --exclude "hypr/monitors.conf" -m
```

Both machines share the base targets (hypr, kitty, etc.) and base excludes, but each has its own customizations on top.
