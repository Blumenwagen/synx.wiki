# Profiles

Profiles are named presets that overlay config files into `~/.config`. Use them to quickly switch between different setups — like smooth vs snappy animations, or desktop vs laptop monitor layouts.

## How It Works

A profile is a directory under `~/.config/synx/profiles/<name>/` containing files that get copied into `~/.config` when applied, preserving directory structure.

```
~/.config/synx/profiles/
├── smooth/
│   └── hypr/
│       └── animations.conf       ← smooth animation settings
├── snappy/
│   └── hypr/
│       └── animations.conf       ← fast, minimal animations
└── desktop/
    └── hypr/
        └── monitors.conf         ← desktop monitor layout
```

When you run `synx --profile smooth`, the file at `profiles/smooth/hypr/animations.conf` gets copied to `~/.config/hypr/animations.conf`.

## Usage

### Create a profile

```bash
synx --profile-create smooth
```

This creates `~/.config/synx/profiles/smooth/`. Then add your overlay files:

```bash
mkdir -p ~/.config/synx/profiles/smooth/hypr
cp ~/.config/hypr/animations.conf ~/.config/synx/profiles/smooth/hypr/
# Edit the copy to your liking
```

### Apply a profile

```bash
synx --profile smooth
```

This copies all files from the profile into `~/.config`, then auto-reloads Hyprland if any `hypr/` files were changed.

### List profiles

```bash
synx --profile-list
```

Shows all profiles with file counts and marks the active one:

```
● smooth (2 file(s), active)
○ snappy (1 file(s))
○ desktop (3 file(s))
```

### Delete a profile

```bash
synx --profile-delete smooth
```

## Example: Animation Switching

Set up two profiles for different Hyprland animation styles:

**1. Create the profiles:**

```bash
synx --profile-create smooth
synx --profile-create snappy
```

**2. Add smooth animations:**

```bash
mkdir -p ~/.config/synx/profiles/smooth/hypr
cat > ~/.config/synx/profiles/smooth/hypr/animations.conf << 'EOF'
animations {
    enabled = true
    bezier = myBezier, 0.05, 0.9, 0.1, 1.05
    animation = windows, 1, 7, myBezier
    animation = windowsOut, 1, 7, default, popin 80%
    animation = fade, 1, 7, default
    animation = workspaces, 1, 6, default
}
EOF
```

**3. Add snappy animations:**

```bash
mkdir -p ~/.config/synx/profiles/snappy/hypr
cat > ~/.config/synx/profiles/snappy/hypr/animations.conf << 'EOF'
animations {
    enabled = true
    bezier = quick, 0.15, 0, 0.1, 1
    animation = windows, 1, 2, quick
    animation = windowsOut, 1, 2, quick, popin 80%
    animation = fade, 1, 2, quick
    animation = workspaces, 1, 2, quick
}
EOF
```

**4. Switch between them:**

```bash
synx --profile smooth    # Buttery smooth
synx --profile snappy    # Instant snaps
```

Hyprland reloads automatically after applying.

## Notes

- Profiles only overlay files — they don't remove files that aren't in the profile
- The active profile is tracked in `~/.config/synx/active_profile`
- Profile files can be any config, not just Hyprland — waybar themes, kitty colors, etc.
