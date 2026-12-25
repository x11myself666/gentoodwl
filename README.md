# Gentoo `dwl` Dotfiles

Personal **dwl** (Wayland compositor inspired by *dwm*) configuration featuring a minimalist monochrome color scheme on Gentoo Linux.

## Directory Structure

```text
.
├── dwl/            # dwl source code & configuration (config.h, patches, etc.)
├── dwl-status/     # Status bar script/binary for dwl
├── foot.ini        # Foot terminal emulator configuration
└── wal4.jpg        # Desktop wallpaper
```

## Dependencies

Based on `dwl/config.h`, make sure the following packages are installed on your Gentoo system:

### Build & Core Wayland
* `dev-libs/wayland`, `dev-libs/wayland-protocols`, `gui-libs/wlroots`
* `x11-libs/libxkbcommon`, `dev-libs/libinput`, `x11-libs/pixman`, `dev-libs/fcft`
* `media-fonts/noto` (provides `Noto Sans Mono` for the bar)

### Utilities & Applications
* **Terminal:** `gui-apps/foot`
* **App Launcher:** `gui-apps/wmenu`
* **Wallpaper:** `gui-apps/swaybg`
* **Screenshot & Clipboard:** `gui-apps/grim`, `gui-apps/slurp`, `gui-apps/wl-clipboard`
* **Audio & Brightness:** `media-video/wireplumber` (`wpctl`), `media-video/pipewire`, `app-misc/brightnessctl`
* **File Manager & Browser:** `xfce-base/thunar`, `www-client/firefox-bin`

Quick install via Portage:
```bash
sudo emerge -av gui-apps/foot gui-apps/wmenu gui-apps/swaybg gui-apps/grim gui-apps/slurp gui-apps/wl-clipboard app-misc/brightnessctl xfce-base/thunar www-client/firefox-bin media-fonts/noto
```

## File Placement & Installation

1. **Clone this repository:**
   ```bash
   git clone https://github.com ~/dotfiles
   cd ~/dotfiles
   ```

2. **Place the source and config files into their target paths:**
   ```bash
   mkdir -p ~/.local/src ~/.config/foot ~/Pictures
   cp -r dwl ~/.local/src/dwl
   cp foot.ini ~/.config/foot/foot.ini
   cp wal4.jpg ~/Pictures/wal4.jpg
   ```
   > **Note:** The wallpaper path in `dwl/config.h` is hardcoded to `/home/fxy/Pictures/wal4.jpg`. Update the `fxy` username in `config.h` if yours differs.

3. **Build & Install `dwl`:**
   ```bash
   cd ~/.local/src/dwl
   sudo make clean install
   ```

4. **Set up `dwl-status`:**
   Place `dwl-status` into your local source or binary path (e.g., `~/.local/src/dwl-status` or `~/.local/bin/`) so it can be piped into `dwl` on startup.

## Running `dwl`

Launch from a TTY by piping your status bar output into `dwl`:
```bash
dwl-status | dwl
```
*(Adjust the command to match the executable name inside your `dwl-status/` directory).*

## Keybindings (`Mod` = `Super` / `Logo`)

| Key | Action |
| :--- | :--- |
| `Mod + Shift + Enter` | Spawn terminal (`foot`) |
| `Mod + p` | Spawn app launcher (`wmenu-run`) |
| `Mod + q` | Launch browser (`firefox-bin`) |
| `Mod + e` | Launch file manager (`thunar`) |
| `Mod + s` | Area screenshot (saves to `~/Pictures` & copies to clipboard) |
| `Mod + Shift + S` | Fullscreen screenshot |
| `Mod + Shift + C` | Close focused window |
| `Mod + b` | Toggle status bar visibility |
| `Mod + t / f / m` | Switch layout: Tile (`[]=`) / Floating (`><>`) / Monocle (`[M]`) |
| `Mod + 1..9` | Switch to tag (workspace) |
| `Mod + Shift + Q` | Quit `dwl` |

