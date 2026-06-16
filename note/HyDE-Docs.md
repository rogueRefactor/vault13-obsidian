# HyDE: A beginner-friendly map of what this repository does

This document was written from an inspection of the local repository at `/home/arpan/HyDE`.

Goal: remove the black-box feeling. HyDE is not magic. It is mostly:

1. A package list for a Hyprland desktop.
2. A collection of dotfiles under `Configs/`.
3. Installer/restorer scripts under `Scripts/` that copy those dotfiles into your home directory and enable a few services.
4. A large helper-script layer under `~/.local/lib/hyde` and `hyde-shell` that powers theme switching, wallpapers, Waybar, Rofi menus, screenshots, volume/brightness keys, and other desktop conveniences.
5. Theme/font/cursor/SDDM/GRUB archives under `Source/arcs/` plus remote themes pulled from `HyDE-Project/hyde-themes`.

If you want to recreate the rice yourself, you do not need to copy everything at once. The core idea is: install Hyprland and the companion tools, understand the `hyprland.conf` source chain, then selectively recreate the visual layer: wallpaper, Wallbash colors, Waybar, Rofi, Kitty, GTK/Qt, lock/logout screens, and shell prompt.

---

## 1. Repository overview

Top-level files/folders found:

```text
/home/arpan/HyDE
├── README.md                 Main upstream README/install instructions
├── KEYBINDINGS.md            Human-facing keybinding reference
├── Hyprdots-to-HyDE.md       Project history / migration note
├── Scripts/                  Installer, restore, service, theme, uninstall scripts
├── Configs/                  Dotfiles that get copied into your home directory
├── Source/
│   ├── arcs/                 Compressed assets: fonts, cursor, SDDM, GRUB, Firefox, etc.
│   ├── assets/               Screenshots/readme images/keybinding docs
│   ├── docs/                 Translated docs
│   └── misc/                 Misc assets like face icon and browser config
├── flake.nix / flake.lock    Nix/HyDEVM support, not the normal Arch install path
└── .github/, TESTING.md, etc. Development metadata
```

Important counts from the local repo:

```text
Scripts: 40 files
Configs: 619 files
Configs/.config: 235 files
Configs/.local/lib/hyde: 120 helper scripts/files
Configs/.local/share/hypr: 9 shared Hyprland config files
Configs/.local/share/waybar: 124 Waybar-related files
Source/arcs: 18 archived asset bundles
```

Beginner translation:

- `Scripts/` is the installer brain.
- `Configs/` is the actual rice.
- `Configs/.local/lib/hyde` is the runtime automation layer.
- `Source/arcs` contains bundled things the installer extracts: fonts, cursor theme, SDDM themes, GRUB themes, Firefox user config, etc.

---

## 2. The install flow in plain English

The main entrypoint is:

```bash
/home/arpan/HyDE/Scripts/install.sh
```

Running `./install.sh` with no arguments is treated like:

```bash
./install.sh -irs
```

Meaning:

- `-i`: install packages
- `-r`: restore/copy configs
- `-s`: enable services

Other options discovered in `install.sh`:

```text
-i  Install packages without configs
-d  Install packages with defaults / --noconfirm
-r  Restore config files
-s  Enable system services
-n  Ignore Nvidia actions
-h  Re-evaluate shell options
-m  Do not reinstall/import themes
-t  Dry run / test run without executing actions
```

Very important: `-n` alone does not mean “install but skip Nvidia”. The script comments say to use something like:

```bash
./install.sh -irsn
```

### Full install sequence

When run normally, `install.sh` does roughly this:

1. Source shared functions from `Scripts/global_fn.sh`.
2. Parse install flags.
3. If doing install + restore, run `Scripts/install_pre.sh`.
4. Build package list from `Scripts/pkg_core.lst` plus optional user package list.
5. Detect Nvidia GPU and add driver/header packages if needed.
6. Ask which AUR helper to use: `yay`, `paru`, `yay-bin`, or `paru-bin`.
7. Ask which shell to use: `zsh` or `fish`.
8. Run `Scripts/install_pkg.sh` to install Arch repo packages and AUR packages.
9. If restoring configs, run:
   - `Scripts/restore_fnt.sh`
   - `Scripts/restore_cfg.sh`
   - `Scripts/restore_thm.sh`
10. Generate wallpaper cache, switch theme, update Waybar.
11. If install + restore, run `Scripts/install_pst.sh`.
12. Run latest migration script from `Scripts/migrations/`.
13. If service flag enabled, run `Scripts/restore_svc.sh`.
14. Ask whether to reboot.

So HyDE is not just “install Hyprland”. It changes packages, bootloader config, pacman config, dotfiles, fonts, themes, services, display manager, shell, and runtime helper scripts.

---

## 3. What global_fn.sh provides

File:

```text
Scripts/global_fn.sh
```

This file defines shared variables and helper functions used by the installer.

Important variables:

```bash
cloneDir = parent directory of Scripts/  # usually /home/arpan/HyDE
confDir  = $XDG_CONFIG_HOME or ~/.config
cacheDir = $XDG_CACHE_HOME/hyde or ~/.cache/hyde
aurList  = yay paru
shlList  = zsh fish
pacmanCmd = Configs/.local/lib/hyde/pm.sh
```

Important functions:

- `pkg_installed <pkg>`: checks `pacman -Q`.
- `pkg_available <pkg>`: checks if package is available through HyDE's package manager wrapper.
- `aur_available <pkg>`: checks AUR availability.
- `chk_list <var> <packages...>`: finds the first installed package from a list and exports the result.
- `nvidia_detect`: checks `lspci` output and can print the matching Nvidia DKMS driver from `Scripts/nvidia-db/`.
- `prompt_timer`: timed prompt with default behavior.
- `print_log`: colored terminal logging and log-file writing under `~/.cache/hyde/logs/<timestamp>/`.

This is why installer output looks fancy and why logs are saved.

---

## 4. System changes HyDE makes before installing packages

File:

```text
Scripts/install_pre.sh
```

This is one of the most “black-box OS change” scripts. It can touch system-level files.

### 4.1 GRUB changes

If `grub` is installed and `/boot/grub/grub.cfg` exists:

- Creates backups:
  - `/etc/default/grub.hyde.bkp`
  - `/boot/grub/grub.hyde.bkp`
- If Nvidia is detected and not skipped, it adds:

```text
nvidia_drm.modeset=1
```

to `GRUB_CMDLINE_LINUX_DEFAULT`.

- It asks whether to install a GRUB theme:
  - `Retroboot` dark theme
  - `Pochita` light theme
- If selected, extracts the theme from `Source/arcs/Grub_*.tar.gz` into:

```text
/usr/share/grub/themes/
```

- Then it edits `/etc/default/grub` and runs:

```bash
grub-mkconfig -o /boot/grub/grub.cfg
```

### 4.2 systemd-boot changes

If systemd-boot is detected and Nvidia is detected:

- Backs up boot entry files under `/boot/loader/entries/` as `*.conf.hyde.bkp`.
- Adds:

```text
quiet splash nvidia_drm.modeset=1
```

to boot entry options.

### 4.3 pacman.conf changes

If `/etc/pacman.conf` exists and no HyDE backup exists:

- Backs up:

```text
/etc/pacman.conf.hyde.bkp
```

- Enables/modifies:

```text
Color
ILoveCandy
VerbosePkgLists
ParallelDownloads = 5
[multilib]
```

- Runs:

```bash
sudo pacman -Syyu
sudo pacman -Fy
```

### 4.4 Chaotic AUR

If `[chaotic-aur]` is not already in `/etc/pacman.conf`, HyDE asks whether to install Chaotic AUR.

If accepted, it runs:

```bash
sudo pacman-key --init
sudo Scripts/chaotic_aur.sh --install
```

Beginner note: Chaotic AUR is a third-party binary package repository for many AUR packages. It can make installs faster, but it also adds another package source to your OS.

---

## 5. Package installation: what HyDE installs

Core package list:

```text
Scripts/pkg_core.lst
```

The package list is grouped into categories.

### 5.1 System/audio/network/bluetooth

HyDE installs or expects:

```text
uwsm
pipewire
pipewire-alsa
pipewire-audio
pipewire-jack
pipewire-pulse
gst-plugin-pipewire
wireplumber
pavucontrol
pamixer
networkmanager
network-manager-applet
bluez
bluez-utils
blueman
brightnessctl
playerctl
udiskie
```

Purpose:

- PipeWire stack handles audio/video routing.
- WirePlumber manages PipeWire sessions.
- NetworkManager + applet provide network service + tray UI.
- BlueZ/Blueman provide Bluetooth service + GUI/tray.
- Brightnessctl/playerctl provide laptop key controls.
- Udiskie handles removable drives.

### 5.2 Display manager

```text
sddm
qt5-quickcontrols
qt5-quickcontrols2
qt5-graphicaleffects
```

Purpose: graphical login screen, with theme support.

### 5.3 Window manager / Wayland desktop

```text
hyprland
dunst
rofi
waybar
awww
hyprlock
wlogout
grim
hyprpicker
slurp
satty
cliphist
wl-clip-persist
hyprsunset
```

Purpose:

- Hyprland: compositor/window manager.
- Dunst: notifications.
- Rofi: app/window/menu launcher.
- Waybar: top/bottom panel.
- Awww: wallpaper backend used by this HyDE version.
- Hyprlock: lock screen.
- Wlogout: logout/power menu.
- Grim/slurp/satty: screenshots and annotation.
- Cliphist: clipboard history.
- Hyprsunset: blue-light/night-light filter.

### 5.4 Desktop dependencies

```text
hyprpolkitagent
xdg-desktop-portal-hyprland
xdg-desktop-portal-gtk
xdg-user-dirs
pacman-contrib
parallel
jq
imagemagick
qt5-imageformats
ffmpegthumbs
kde-cli-tools
libnotify
noto-fonts-emoji
```

Purpose:

- Polkit agent: GUI auth prompts for admin tasks.
- XDG portals: screen sharing, file pickers, Flatpak/Wayland integration.
- jq/ImageMagick/parallel: script dependencies.
- KDE thumbnail tools help Dolphin previews.

### 5.5 Theming

```text
nwg-look
qt5ct
qt6ct
kvantum
kvantum-qt5
qt5-wayland
qt6-wayland
```

Purpose:

- GTK theme control: `nwg-look`.
- Qt theme control: `qt5ct`, `qt6ct`.
- Kvantum: SVG theme engine for Qt apps.

### 5.6 Applications

```text
firefox
kitty
dolphin
ark
unzip
vim
code
nwg-displays
fzf
```

Purpose:

- Firefox browser.
- Kitty terminal.
- Dolphin file manager.
- Ark archive manager.
- Vim/Code editors.
- Nwg-displays monitor GUI.
- Fzf fuzzy finder.

### 5.7 Shell

```text
starship | zsh
starship | fish
fastfetch
```

The pipe format means “install this if dependency is present/selected”. For example, Starship is relevant if zsh or fish is used.

### 5.8 HyDE-specific

```text
hypridle
```

Purpose: idle daemon for locking/suspend-like behavior.

---

## 6. How packages are installed

File:

```text
Scripts/install_pkg.sh
```

Process:

1. Ensures an AUR helper exists by running `Scripts/install_aur.sh`.
2. Reads `install_pkg.lst`, generated from `pkg_core.lst` plus optional user packages.
3. Optionally removes blacklisted packages if `pkg_black.lst` exists.
4. Splits packages into:
   - Arch repo packages
   - AUR packages
   - unknown packages
5. Installs repo packages with:

```bash
sudo pacman -S <packages>
```

6. Installs AUR packages with:

```bash
yay -S <packages>
# or paru -S <packages>
```

Important: package installation is dependency-aware using the pipe format:

```text
package|dependency1 dependency2
```

If dependencies are missing and not in the install list, the package can be skipped.

---

## 7. Fonts, cursors, GTK theme, icons

File:

```text
Scripts/restore_fnt.sh
Scripts/restore_fnt.lst
```

HyDE extracts archives from `Source/arcs/` into font/icon/theme locations.

From `restore_fnt.lst`:

```text
Font_CascadiaCove      -> ~/.local/share/fonts
Font_MaterialDesign    -> ~/.local/share/fonts
Font_JetBrainsMono     -> ~/.local/share/fonts
Font_MapleNerd         -> ~/.local/share/fonts
Font_MononokiNerd      -> ~/.local/share/fonts
Font_NotoSansCJK       -> ~/.local/share/fonts
Font_NotoSansCJK       -> /usr/local/share/fonts
Cursor_BibataIce       -> /usr/local/share/icons
Cursor_BibataIce       -> ~/.local/share/icons
Gtk_Wallbash           -> ~/.local/share/themes
Icon_Wallbash          -> ~/.local/share/icons
```

Then it runs:

```bash
fc-cache -f
```

Beginner translation:

- HyDE bundles its own preferred fonts.
- It installs Bibata Ice cursor theme.
- It installs GTK/Icon themes used by Wallbash.
- Some assets are installed system-wide with sudo if the target path is not writable.

---

## 8. Dotfile restore system: how HyDE copies configs

Main file:

```text
Scripts/restore_cfg.sh
```

The copy rules are defined in:

```text
Scripts/restore_cfg.psv
```

`psv` means pipe-separated values.

Format:

```text
flag|path|target|dependency
```

Example:

```text
P|${HOME}/.config/hypr|hyprland.conf|hyprland
```

Meaning:

- If `hyprland` package is installed,
- copy `Configs/.config/hypr/hyprland.conf`
- into `~/.config/hypr/hyprland.conf`,
- using flag `P` behavior.

### 8.1 Restore flags

From `restore_cfg.psv` and `restore_cfg.sh`:

```text
P = Populate/Preserve
    Copy only if missing, preserve existing user file.

S = Sync
    Copy from HyDE into target and overwrite matching listed files.

O = Overwrite
    Move existing target to backup, then copy HyDE version.

B = Backup only
    Only back up existing target.

T = Trash
    Move existing target into HyDE backup directory.

I = Ignore
    Do not process this line.
```

All backups go under a timestamped directory like:

```text
~/.config/cfg_backups/YYMMDD_HHhMMmSSs/
```

This is very important. HyDE does not simply destroy everything silently; it usually moves/copies old configs to `~/.config/cfg_backups`. But `S` and `O` can still overwrite the active files you use.

### 8.2 Major things copied into your home directory

HyDE copies/configures these areas:

```text
~/.config/hyde
~/.config/hypr
~/.config/systemd/user
~/.config/uwsm
~/.local/share/hypr
~/.local/share/hyde
~/.local/lib/hyde
~/.local/share/wallbash
~/.local/bin/hyde-shell
~/.local/bin/hydectl
~/.config/gtk-3.0
~/.config/nwg-look
~/.config/xsettingsd
~/.gtkrc-2.0
~/.config/Kvantum
~/.config/qt5ct
~/.config/qt6ct
~/.config/waybar
~/.local/share/waybar
~/.config/kitty
~/.config/fish
~/.config/zsh
~/.config/starship
~/.config/vim
~/.config/dolphinrc and KDE/Dolphin files
~/.config/dunst
~/.config/rofi
~/.config/wlogout
~/.config/swaylock
~/.config/hypr/hyprlock.conf
~/.config/hypr/hypridle.conf
~/.config/hypr/hyprsunset.conf
```

### 8.3 The Hyprland safety hook

`restore_cfg.sh` has a `hyprland_hook` that checks whether your `~/.config/hypr/hyprland.conf` contains the marker:

```text
$HYDE_HYPRLAND
```

If the marker is missing, it backs up your current config and restores HyDE's default config.

This is why removing the marker from HyDE's `hyprland.conf` can cause HyDE to replace your file later.

---

## 9. Theme import system

Files:

```text
Scripts/restore_thm.sh
Scripts/themepatcher.sh
Scripts/themepatcher.lst
```

`restore_thm.sh` reads `themepatcher.lst` and imports official themes.

Themes listed locally:

```text
Catppuccin Mocha
Catppuccin Latte
Rosé Pine
Tokyo Night
Material Sakura
Graphite Mono
Decay Green
Edge Runner
Frosted Glass
Gruvbox Retro
Synth Wave
Nordic Blue
```

Each theme points to a branch/folder in:

```text
https://github.com/HyDE-Project/hyde-themes
```

The installer creates theme paths like:

```text
~/.config/hyde/themes/<theme name>/
```

and runs `themepatcher.sh` for each theme unless theme installation is disabled with `-m`.

Beginner translation:

HyDE's rice is not only inside this repository. The official theme colors/wallpapers are pulled from a separate `hyde-themes` repository.

---

## 10. Post-install system changes

File:

```text
Scripts/install_pst.sh
```

This happens after package install and config restore.

### 10.1 SDDM login manager

If `sddm` is installed:

- Ensures `/etc/sddm.conf.d` exists.
- Asks which SDDM theme to use:
  - Candy
  - Corners
- Extracts theme archive from:

```text
Source/arcs/Sddm_Candy.tar.gz
Source/arcs/Sddm_Corners.tar.gz
```

into:

```text
/usr/share/sddm/themes/
```

- Copies the theme config into:

```text
/etc/sddm.conf.d/the_hyde_project.conf
```

- May copy a user face icon into:

```text
/usr/share/sddm/faces/<user>.face.icon
```

### 10.2 Dolphin as default file manager

If `dolphin` and `xdg-utils` are installed, HyDE runs:

```bash
xdg-mime default org.kde.dolphin.desktop inode/directory
```

So opening folders uses Dolphin.

### 10.3 Shell setup

Runs:

```text
Scripts/restore_shl.sh
```

This can:

- Detect zsh/fish.
- Ask whether to install/update Oh My Zsh.
- Clone zsh plugins listed in `Scripts/restore_zsh.lst`.
- Modify `hyde_plugins=(...)` in zsh env file.
- Change your login shell using:

```bash
chsh -s $(which zsh)
# or fish
```

### 10.4 Flatpak prompt

There is a Flatpak-related prompt, but the local logic says:

```bash
if ! pkg_installed flatpak; then
    ... prompt install flatpaks ...
else
    flatpak is already installed
fi
```

This means it prompts only when the `flatpak` package is not installed, which is a little surprising. The list is in:

```text
Scripts/extra/custom_flat.lst
```

---

## 11. Services enabled by HyDE

File:

```text
Scripts/restore_svc.sh
Scripts/restore_svc.lst
```

The service list currently enables:

```text
NetworkManager|root|enable --now
bluetooth|root|enable --now
sddm|root|enable
```

Meaning:

```bash
sudo systemctl enable --now NetworkManager.service
sudo systemctl enable --now bluetooth.service
sudo systemctl enable sddm.service
```

So HyDE turns on network, bluetooth, and graphical login.

---

## 12. The Hyprland config architecture

This is the most important part to understand if you want to recreate the rice.

HyDE uses a layered Hyprland setup. Your visible `~/.config/hypr/hyprland.conf` is only a small entrypoint.

Template source in repo:

```text
Configs/.config/hypr/hyprland.conf
```

Content summary:

```hyprlang
$HYDE_HYPRLAND=set # marker, do not remove
source = $HOME/.local/share/hyde/hyprland.conf
source = ./keybindings.conf
source = ./windowrules.conf
source = ./monitors.conf
source = ./userprefs.conf
```

So the user-facing config sources:

1. HyDE's large shared config from `~/.local/share/hyde/hyprland.conf`.
2. User keybindings from `~/.config/hypr/keybindings.conf`.
3. User window rules from `~/.config/hypr/windowrules.conf`.
4. User monitor settings from `~/.config/hypr/monitors.conf`.
5. User preferences from `~/.config/hypr/userprefs.conf`.

### 12.1 Shared HyDE Hyprland config

Source file in repo:

```text
Configs/.local/share/hyde/hyprland.conf
```

This file says “DO NOT EDIT” and sources the deeper HyDE defaults:

```hyprlang
source = $XDG_DATA_HOME/hypr/env.conf
source = $XDG_DATA_HOME/hypr/variables.conf
source = $XDG_DATA_HOME/hypr/defaults.conf
source = $XDG_DATA_HOME/hypr/windowrules.conf
source = $XDG_DATA_HOME/hypr/dynamic.conf
source = $XDG_DATA_HOME/hypr/startup.conf
source = $XDG_CONFIG_HOME/hypr/workflows.conf
source = $XDG_DATA_HOME/hypr/finale.conf
```

Translated:

- `env.conf`: Wayland/Qt/Gtk/XDG environment variables.
- `variables.conf`: app variables, startup command variables, theme variables, cursor/font variables.
- `defaults.conf`: monitor fallback, opacity, blur, animations, input defaults, gestures, layout, misc.
- `windowrules.conf`: built-in rules for dialogs, popups, picture-in-picture, layer blur.
- `dynamic.conf`: theme/color/wallbash/nvidia/animations/shader/state generated config sources.
- `startup.conf`: programs launched at Hyprland startup.
- `workflows.conf`: workflow overrides.
- `finale.conf`: final exported/frozen HyDE variables.

This layered model is powerful, but it feels black-box because the true config is spread across `~/.config/hypr`, `~/.local/share/hypr`, `~/.config/hypr/themes`, and `~/.local/state/hyde`.

### 12.2 Where you should edit

For a personal rice, edit/copy ideas from:

```text
~/.config/hypr/userprefs.conf
~/.config/hypr/keybindings.conf
~/.config/hypr/windowrules.conf
~/.config/hypr/monitors.conf
~/.config/hypr/themes/*.conf
~/.config/waybar/
~/.config/rofi/
~/.config/kitty/
```

Avoid editing these directly unless you intentionally fork HyDE internals:

```text
~/.local/share/hyde/hyprland.conf
~/.local/share/hypr/*.conf
~/.local/lib/hyde/*
```

---

## 13. Hyprland environment variables

File:

```text
Configs/.local/share/hypr/env.conf
```

Important variables HyDE sets:

```text
QT_AUTO_SCREEN_SCALE_FACTOR=1
QT_QPA_PLATFORM=wayland;xcb
QT_WAYLAND_DISABLE_WINDOWDECORATION=1
QT_QPA_PLATFORMTHEME=qt6ct
MOZ_ENABLE_WAYLAND=1
GDK_SCALE=1
ELECTRON_OZONE_PLATFORM_HINT=auto
XDG_CURRENT_DESKTOP=Hyprland
XDG_SESSION_TYPE=wayland
XDG_SESSION_DESKTOP=Hyprland
XDG_CONFIG_HOME=$HOME/.config
XDG_CACHE_HOME=$HOME/.cache
XDG_DATA_HOME=$HOME/.local/share
XDG_STATE_HOME=$HOME/.local/state
PATH=$HOME/.local/bin:$HOME/.local/lib/hyde:...
```

Meaning:

- Qt apps prefer Wayland and use qt6ct for theme settings.
- Firefox uses Wayland.
- Electron apps use Ozone auto mode.
- HyDE's helper scripts are added to PATH.

This is one of the reasons apps integrate nicely under Hyprland.

---

## 14. Hyprland defaults: visuals and behavior

File:

```text
Configs/.local/share/hypr/defaults.conf
```

Important defaults:

```hyprlang
monitor = ,preferred,auto,auto
```

This means “for any monitor, use preferred resolution, automatic position, automatic scale”.

Visual defaults:

```hyprlang
decoration {
    dim_special = 0.3
    active_opacity = 0.90
    inactive_opacity = 0.75
    fullscreen_opacity = 1
    blur { special = true }
}
```

Animations:

```hyprlang
animations {
    enabled = yes
    bezier = wind, 0.05, 0.9, 0.1, 1.05
    animation = windows, 1, 6, wind, slide
    animation = fade, 1, 10, default
    animation = workspaces, 1, 5, wind
}
```

Input/misc:

```hyprlang
input {
    accel_profile = flat
    numlock_by_default = true
}

gesture = 3, horizontal, workspace

dwindle {
    pseudotile = yes
    preserve_split = yes
}

misc {
    disable_hyprland_logo = true
    disable_splash_rendering = true
    force_default_wallpaper = 0
    allow_session_lock_restore = true
}

xwayland {
    force_zero_scaling = true
}
```

If you build your own rice, these are a good starting point.

---

## 15. Hyprland startup programs

File:

```text
Configs/.local/share/hypr/startup.conf
```

HyDE starts these at session startup:

```text
dbus-update-activation-environment
systemctl --user import-environment
resetxdgportal.sh
polkit auth agent
Waybar watcher
Dunst notifications
Wallpaper daemon
cliphist text watcher
cliphist image watcher
nm-applet
udiskie
blueman-applet
battery notify daemon
hypridle
hyprsunset
hyde-config service/parser
set cursor theme/size
```

Exact conceptual commands are defined as variables in:

```text
Configs/.local/share/hypr/variables.conf
```

Examples:

```hyprlang
$start.BAR = hyde-shell app -u hyde-$XDG_SESSION_DESKTOP-waybar-watcher.service -t service -- waybar.py --watch
$start.WALLPAPER = hyde-shell app -u hyde-$XDG_SESSION_DESKTOP-wallpaper.service -t service -- wallpaper.sh --start --global
$start.NOTIFICATIONS = hyde-shell app -t service dunst
$start.TEXT_CLIPBOARD = hyde-shell app -t service wl-paste --type text --watch cliphist store
$start.NETWORK_MANAGER = hyde-shell app -t service nm-applet --indicator
$start.IDLE_DAEMON = hyde-shell app -t service hypridle
```

Beginner translation:

HyDE does not simply launch apps directly. It often wraps them in:

```bash
hyde-shell app -t service ...
```

That helper likely creates/manages transient systemd user services via `app2unit.sh`. This gives better process management than raw `exec-once = waybar`.

---

## 16. Keybindings: what Super does

File:

```text
Configs/.config/hypr/keybindings.conf
KEYBINDINGS.md
```

Important bindings from the inspected config:

### Window/session

```text
Super + Q              close focused window through hyde-shell dontkillsteam
Alt + F4               close focused window through hyde-shell dontkillsteam
Super + Delete         kill Hyprland session / logout
Super + W              toggle floating
Super + G              toggle group
Shift + F11            fullscreen
Super + L              lock screen
Ctrl + Alt + Delete    logout menu
RightAlt + RightCtrl   toggle/reload Waybar
```

### App launchers

```text
Super + T              terminal
Super + Alt + T        dropdown terminal
Super + E              file explorer
Super + C              editor
Super + B              browser
Ctrl + Shift + Esc     system monitor
```

### Rofi menus

```text
Super + A              app finder
Super + Tab            window switcher
Super + Shift + E      file finder
Super + /              keybinding hint
Super + ,              emoji picker
Super + .              glyph picker
Super + V              clipboard
Super + Shift + V      clipboard manager
Super + Shift + A      select Rofi launcher style
```

### Audio/media/brightness

```text
F10 / XF86AudioMute        mute output
F11 / XF86AudioLowerVolume volume down
F12 / XF86AudioRaiseVolume volume up
XF86AudioMicMute           mic mute
media keys                 playerctl play/pause/next/previous
brightness keys            brightnesscontrol via hyde-shell
```

### Screenshots

```text
Super + P              snip screen
Super + Ctrl + P       freeze and snip screen
Super + Alt + P        screenshot current monitor
Print                  screenshot all monitors
Super + Shift + P      color picker
```

### Theme/wallpaper/rice

```text
Super + Alt + Right    next global wallpaper
Super + Alt + Left     previous global wallpaper
Super + Shift + W      select global wallpaper
Super + Alt + Up       next Waybar layout
Super + Alt + Down     previous Waybar layout
Super + Shift + R      Wallbash mode selector
Super + Shift + T      theme selector
Super + Shift + Y      animation selector
Super + Shift + U      Hyprlock layout selector
```

### Workspaces

```text
Super + 1..0           go to workspace 1..10
Super + Shift + 1..0   move focused window to workspace 1..10
Super + Ctrl + Left/Right       relative workspace navigation
Super + Ctrl + Alt + Left/Right move window to relative workspace
Super + S              toggle scratchpad/special workspace
Super + Shift + S      move to scratchpad
Super + Alt + S        move silently to scratchpad
Super + mouse scroll   change workspace
```

---

## 17. The `hyde-shell` command layer

Installed from:

```text
Configs/.local/bin/hyde-shell
```

Copied to:

```text
~/.local/bin/hyde-shell
```

This is a major reason HyDE feels like its own desktop environment.

`hyde-shell`:

- Sets important paths:

```bash
BIN_DIR=~/.local/bin
LIB_DIR=~/.local/lib
SHARE_DIR=~/.local/share
PATH=~/.config/hyde/scripts:~/.local/bin:~/.local/lib/hyde:$PATH
HYDE_SCRIPTS_PATH=~/.config/hyde/scripts:~/.local/lib/hyde:~/.local/share/waybar/scripts:~/.config/waybar/scripts
```

- Initializes HyDE shell state.
- Loads `~/.local/lib/hyde/globalcontrol.sh`.
- Can initialize a Python virtual environment:

```bash
hyde-shell pyinit
```

- Can show version/release notes.
- Can list available HyDE scripts.
- Dispatches commands to scripts inside `~/.local/lib/hyde`.

Examples from keybindings:

```bash
hyde-shell rofilaunch
hyde-shell wallpaper
hyde-shell themeselect
hyde-shell wallbashtoggle
hyde-shell screenshot
hyde-shell volumecontrol
hyde-shell brightnesscontrol
hyde-shell cliphist
hyde-shell gamemode
hyde-shell logoutlaunch
hyde-shell lock-session
```

Beginner translation:

HyDE has a mini command framework. Many desktop actions do not call `rofi`/`grim`/`waybar` directly; they call `hyde-shell`, and `hyde-shell` delegates to one of the 120 helper scripts in `~/.local/lib/hyde`.

---

## 18. Important helper scripts under `.local/lib/hyde`

Local repo path:

```text
Configs/.local/lib/hyde/
```

Installed path:

```text
~/.local/lib/hyde/
```

Notable groups:

### Wallpaper/theme/wallbash

```text
wallpaper.sh
wallpaper/cache.sh
wallpaper/select.sh
wallpaper.awww.sh
wallpaper.swww.sh
wallpaper.hyprpaper.sh
wallpaper.kon.sh
wallpaper.mpvpaper.sh
theme.switch.sh
theme.select.sh
themeswitch.sh
themeselect.sh
theme.patch.sh
theme.import.py
wallbash.sh
wallbash.print.colors.sh
wallbashtoggle.sh
color.set.sh
color/hypr.sh
color/dconf.sh
```

These power the dynamic wallpaper and color system.

### Waybar

```text
waybar.py
wbarconfgen.sh
wbarstylegen.sh
cpuinfo.sh
gpuinfo.sh
battery.sh
mediaplayer.py
weather.py
sensorsinfo.py
idle-inhibitor.py
```

These generate/update Waybar configs and module outputs.

### Rofi and menus

```text
rofilaunch.sh
rofiselect.sh
rofi.bookmarks.sh
rofi.websearch.sh
emoji-picker.sh
glyph-picker.sh
calculator.sh
keybinds_hint.sh
keybinds/hint-hyprland.py
quickapps.sh
bookmarks.py
```

### Screenshots/recording/clipboard

```text
screenshot.sh
grimblast
screenshot/grimblast
screenrecord.sh
cliphist.sh
cliphist.image.py
```

### System controls

```text
volumecontrol.sh
brightnesscontrol.sh
lockscreen.sh
logoutlaunch.sh
hyprlock.sh
hyprsunset.sh
gamemode.sh
system.monitor.sh
system.update.sh
resetxdgportal.sh
polkitkdeauth.sh
```

### Package-manager abstraction

```text
pm.sh
pm.py
pm/pacman.py
pm/yay.py
pm/paru.py
pm/flatpak.py
pm/apt.py
pm/dnf.py
```

Interesting: although this install is Arch-focused, HyDE has abstractions for package managers beyond pacman.

---

## 19. Wallbash: the dynamic color idea

HyDE's visual magic is largely Wallbash.

From the inspected configs:

- GTK Wallbash theme is extracted to `~/.local/share/themes`.
- Icon Wallbash theme is extracted to `~/.local/share/icons`.
- Wallbash configs/scripts are copied to:

```text
~/.config/hyde/wallbash
~/.local/share/wallbash
```

- Hyprland dynamic config sources:

```hyprlang
source = $XDG_CONFIG_HOME/hypr/themes/colors.conf
source = $XDG_CONFIG_HOME/hypr/themes/theme.conf
source = $XDG_CONFIG_HOME/hypr/themes/wallbash.conf
```

- Groupbar colors use variables such as:

```hyprlang
$wallbash_pry3ee
$wallbash_pry1ee
$wallbash_pry2ee
$wallbash_pry4ee
$wallbash_txt3ee
$wallbash_txt1ee
```

Beginner translation:

Wallbash extracts or generates a color palette, then writes colors into multiple app configs: Hyprland, Waybar, Rofi, GTK/Qt themes, terminal colors, etc. This is why changing wallpaper/theme changes the whole desktop.

If you recreate the rice manually, Wallbash is the hardest part. A simpler first personal rice can use static colors in:

```text
~/.config/hypr/themes/colors.conf
~/.config/waybar/style.css
~/.config/rofi/*.rasi
~/.config/kitty/theme.conf
~/.config/gtk-3.0/settings.ini
~/.config/qt5ct/qt5ct.conf
~/.config/qt6ct/qt6ct.conf
```

Then later you can add dynamic wallpaper-derived colors.

---

## 20. Waybar setup

Repo paths:

```text
Configs/.config/waybar
Configs/.local/share/waybar
```

Restore rules:

```text
P|~/.config/waybar|user-style.css config.jsonc theme.css style.css|waybar
I|~/.config/waybar|modules styles layouts menus|waybar
S|~/.local/share|waybar|waybar
```

Meaning:

- Some user-facing Waybar files are populated only if missing.
- The full reusable HyDE Waybar library under `~/.local/share/waybar` is synced.
- Internal modules/styles/layouts in `~/.config/waybar` are ignored by the restore file, likely because HyDE wants those mostly in local share now.

Runtime:

```hyprlang
$start.BAR = hyde-shell app ... waybar.py --watch
```

So Waybar is not just static `waybar`. HyDE starts `waybar.py --watch`, which can regenerate/reload layouts/styles.

Keybindings can switch Waybar layout:

```text
Super + Alt + Up
Super + Alt + Down
RightAlt + RightCtrl
```

For your own rice, minimum Waybar pieces are:

```text
~/.config/waybar/config.jsonc
~/.config/waybar/style.css
waybar command in Hyprland startup
```

HyDE's advanced layer adds layout/style generators, module scripts, and dynamic colors.

---

## 21. Rofi setup

Repo path:

```text
Configs/.config/rofi
```

Restore rule:

```text
P|~/.config|rofi|rofi
```

HyDE uses Rofi for:

- app launcher
- window switcher
- file finder
- keybinding hint
- emoji picker
- glyph picker
- clipboard menu
- theme selector
- wallpaper selector
- Waybar/style selectors

Most are launched through helper scripts:

```bash
hyde-shell rofilaunch
hyde-shell rofiselect
hyde-shell keybinds_hint
hyde-shell emoji-picker
hyde-shell glyph-picker
hyde-shell cliphist
hyde-shell themeselect
hyde-shell wallpaper -SG
```

For your own rice, you can start with only:

```bash
rofi -show drun
```

Then gradually recreate HyDE-like menus.

---

## 22. Kitty terminal setup

Repo path:

```text
Configs/.config/kitty
```

Restore rules:

```text
S|~/.config/kitty|hyde.conf theme.conf|kitty
P|~/.config/kitty|kitty.conf|kitty
```

Meaning:

- `kitty.conf` is populated only if missing.
- `hyde.conf` and `theme.conf` are synced/overwritten.

This is likely because `kitty.conf` is the user entrypoint and `theme.conf` is controlled by HyDE theme switching.

For your own rice:

- Put personal terminal settings in `kitty.conf`.
- Keep colors in a separate `theme.conf` so you can swap themes easily.

---

## 23. GTK, Qt, cursor, icon theming

HyDE configures all major toolkit layers:

### GTK

```text
~/.config/gtk-3.0
~/.config/nwg-look
~/.config/xsettingsd
~/.gtkrc-2.0
~/.local/share/themes/Wallbash-Gtk
```

Variables from `variables.conf`:

```text
GTK_THEME=Wallbash-Gtk
ICON_THEME=Tela-circle-dracula
COLOR_SCHEME=prefer-dark
```

### Qt

```text
~/.config/Kvantum
~/.config/qt5ct
~/.config/qt6ct
```

Environment:

```text
QT_QPA_PLATFORMTHEME=qt6ct
```

### Cursor

```text
CURSOR_THEME=Bibata-Modern-Ice
CURSOR_SIZE=24
```

And startup runs:

```bash
hyprctl setcursor $CURSOR_THEME $CURSOR_SIZE
```

Beginner translation:

Linux app theming is split. HyDE touches GTK, Qt, cursor, icon, and Hyprland itself so apps look consistent.

---

## 24. Dunst notifications

Repo path:

```text
Configs/.config/dunst
```

Restore rule:

```text
S|~/.config|dunst|dunst
```

Startup:

```text
$start.NOTIFICATIONS = hyde-shell app -t service dunst
```

Layer rules in Hyprland give notification layers blur/alpha handling.

---

## 25. Lock/logout/idle/night light

HyDE uses:

```text
hyprlock       lock screen
hypridle       idle daemon
wlogout        logout/power menu
hyprsunset     blue-light filter
```

Config paths:

```text
~/.config/hypr/hyprlock.conf
~/.config/hypr/hyprlock/
~/.config/hypr/hypridle.conf
~/.config/hypr/hyprsunset.conf
~/.config/wlogout
~/.config/swaylock
```

Keybindings:

```text
Super + L              lock
Ctrl + Alt + Delete    logout menu
Super + Shift + U      select Hyprlock layout
```

Startup:

```text
hypridle
hyprsunset
```

---

## 26. Dolphin/KDE integration

HyDE installs and configures Dolphin heavily:

```text
dolphin
ark
kde-cli-tools
qt5-imageformats
ffmpegthumbs
```

Config restore includes:

```text
~/.local/state/dolphinstaterc
~/.config/baloofilerc
~/.config/menus/applications.menu
~/.config/dolphinrc
~/.config/kdeglobals
~/.local/share/kio/servicemenus/hydewallpaper.desktop
~/.local/share/kxmlgui5/dolphin
~/.local/share/dolphin
```

Post-install sets Dolphin as default folder opener:

```bash
xdg-mime default org.kde.dolphin.desktop inode/directory
```

The service menu `hydewallpaper.desktop` likely adds right-click wallpaper actions in Dolphin.

---

## 27. Shell setup: zsh/fish/starship

HyDE supports zsh and fish.

Config paths:

```text
~/.zshenv
~/.config/zsh
~/.config/zsh/conf.d
~/.config/zsh/functions
~/.config/zsh/completions
~/.config/fish
~/.config/starship/starship.toml
```

Notable zsh behavior:

- It may install/update Oh My Zsh.
- It clones plugins from `Scripts/restore_zsh.lst`.
- It changes the login shell with `chsh`.

Prompt:

```text
starship
```

System info:

```text
fastfetch
```

---

## 28. VS Code/VSCodium settings

Restore rules include:

```text
~/.config/Code - OSS/User/settings.json
~/.config/Code/User/settings.json
~/.config/VSCodium/User/settings.json
```

Wayland flags:

```text
~/.config/code-flags.conf
~/.config/codium-flags.conf
~/.config/electron-flags.conf
```

This helps Electron/Code run better under Wayland.

---

## 29. Python environment

During config restore, HyDE runs:

```bash
hyde-shell pyinit
```

or:

```bash
~/.local/bin/hyde-shell pyinit
```

`hyde-shell` uses:

```text
~/.local/state/hyde/pip_env/
```

as its Python virtual environment location.

Python scripts in `~/.local/lib/hyde` include:

```text
waybar.py
weather.py
mediaplayer.py
notifications.py
theme.import.py
sensorsinfo.py
cliphist.image.py
keybinds/hint-hyprland.py
pyutils/*
pm.py
```

So HyDE is not pure shell. It uses Python for GUI/menu/data tasks.

---

## 30. Runtime/generated state

HyDE writes state/cache/logs in several places:

```text
~/.cache/hyde/logs/<timestamp>/          installer logs
~/.cache/hyde/wallbash/                  generated color/cache data
~/.local/state/hyde/                     version, generated config, Python env
~/.local/state/hyde/hyprland.conf        generated Hyprland config from config.toml
~/.config/cfg_backups/<timestamp>/       backups of replaced dotfiles
~/.config/hyde/themes/                   installed themes
~/.local/share/hyde/                     shared HyDE data/config/schema/templates
~/.local/lib/hyde/                       helper scripts
```

When debugging, these are the first places to inspect.

---

## 31. How HyDE updates itself

README says update is:

```bash
cd ~/HyDE/Scripts
git fetch --update-shallow --depth 1 origin master
git reset --hard origin/master
./install.sh -r
```

Important warning from README:

- This discards uncommitted local changes in the repo.
- `./install.sh -r` can overwrite configs listed in `restore_cfg.psv`.
- Backups go to `~/.config/cfg_backups`.

If you customize HyDE, do not edit files blindly inside the cloned repo unless you track your changes with git or copy them into your own dotfiles repository.

---

## 32. How to debug your current HyDE system

Useful commands:

```bash
# See HyDE version/info if installed
hyde-shell version

# List HyDE commands available through hyde-shell
hyde-shell --list-script

# Show where helper scripts are
hyde-shell --list-script-path

# Rebuild HyDE Python env
hyde-shell pyinit

# Reload HyDE theme/wallpaper layer
hyde-shell reload

# Check Hyprland config parse/errors
hyprctl reload

# See user services started by HyDE app wrapper
systemctl --user status

# See logs from installer
find ~/.cache/hyde/logs -maxdepth 2 -type f

# See dotfile backups
find ~/.config/cfg_backups -maxdepth 2 -type d
```

Useful files to inspect:

```text
~/.config/hypr/hyprland.conf
~/.config/hypr/userprefs.conf
~/.config/hypr/keybindings.conf
~/.config/hypr/monitors.conf
~/.local/share/hyde/hyprland.conf
~/.local/share/hypr/startup.conf
~/.local/share/hypr/variables.conf
~/.local/share/hypr/defaults.conf
~/.local/share/hypr/dynamic.conf
~/.config/waybar/config.jsonc
~/.config/waybar/style.css
~/.config/rofi
~/.config/kitty
```

---

## 33. How to recreate HyDE as your own rice: staged roadmap

Do not try to rewrite all of HyDE in one day. Build it in layers.

### Stage 1: Minimal Hyprland desktop

Install only essentials:

```bash
sudo pacman -S hyprland xdg-desktop-portal-hyprland xdg-desktop-portal-gtk \
  pipewire pipewire-pulse wireplumber pavucontrol \
  networkmanager bluez bluez-utils \
  kitty rofi waybar dunst hyprlock hypridle wlogout \
  grim slurp satty wl-clipboard cliphist brightnessctl playerctl \
  nwg-look qt5ct qt6ct kvantum qt5-wayland qt6-wayland \
  firefox dolphin ark vim fastfetch starship
```

Enable core services:

```bash
sudo systemctl enable --now NetworkManager.service
sudo systemctl enable --now bluetooth.service
```

If using SDDM:

```bash
sudo pacman -S sddm
sudo systemctl enable sddm.service
```

### Stage 2: Write your own simple Hyprland config

Start with a clean structure:

```text
~/.config/hypr/hyprland.conf
~/.config/hypr/env.conf
~/.config/hypr/variables.conf
~/.config/hypr/keybindings.conf
~/.config/hypr/startup.conf
~/.config/hypr/windowrules.conf
~/.config/hypr/userprefs.conf
```

Copy ideas from HyDE, but keep the source chain simple.

Example entrypoint:

```hyprlang
source = ~/.config/hypr/env.conf
source = ~/.config/hypr/variables.conf
source = ~/.config/hypr/userprefs.conf
source = ~/.config/hypr/windowrules.conf
source = ~/.config/hypr/keybindings.conf
source = ~/.config/hypr/startup.conf
```

### Stage 3: Recreate app startup directly

Instead of HyDE's `hyde-shell app` wrapper, start direct commands first:

```hyprlang
exec-once = dbus-update-activation-environment --systemd --all
exec-once = systemctl --user import-environment WAYLAND_DISPLAY XDG_CURRENT_DESKTOP XDG_SESSION_TYPE XDG_SESSION_DESKTOP
exec-once = /usr/lib/polkit-kde-authentication-agent-1
exec-once = waybar
exec-once = dunst
exec-once = nm-applet --indicator
exec-once = blueman-applet
exec-once = udiskie --no-automount --smart-tray
exec-once = wl-paste --type text --watch cliphist store
exec-once = wl-paste --type image --watch cliphist store
exec-once = hypridle
exec-once = hyprsunset
```

Once this works, you can add wrappers if you want.

### Stage 4: Recreate keybindings

Start with only the bindings you use:

```hyprlang
$mainMod = SUPER
$TERMINAL = kitty
$BROWSER = firefox
$EXPLORER = dolphin
$EDITOR = code

bind = $mainMod, T, exec, $TERMINAL
bind = $mainMod, B, exec, $BROWSER
bind = $mainMod, E, exec, $EXPLORER
bind = $mainMod, A, exec, rofi -show drun
bind = $mainMod, Q, killactive
bind = $mainMod, W, togglefloating
bind = $mainMod, L, exec, hyprlock
bind = $mainMod SHIFT, P, exec, grim -g "$(slurp)" ~/Pictures/Screenshots/$(date +%F_%T).png
```

Then port HyDE's more advanced bindings one by one.

### Stage 5: Recreate the visual theme statically

Use HyDE's selected theme as inspiration, but first avoid dynamic Wallbash.

Create static files:

```text
~/.config/hypr/colors.conf
~/.config/waybar/style.css
~/.config/rofi/config.rasi
~/.config/kitty/theme.conf
~/.config/dunst/dunstrc
```

Choose:

- background color
- foreground text color
- accent color
- border color
- warning/error colors
- font
- opacity/blur settings

### Stage 6: Add wallpaper

Simplest approach:

```bash
sudo pacman -S swww
swww-daemon
swww img /path/to/wallpaper.jpg
```

HyDE currently has helpers for multiple wallpaper backends (`awww`, `swww`, `hyprpaper`, `mpvpaper`, etc.), but you can pick one.

### Stage 7: Add Waybar polish

Start with a static Waybar config:

```text
~/.config/waybar/config.jsonc
~/.config/waybar/style.css
```

Then copy ideas from:

```text
Configs/.local/share/waybar/modules
Configs/.local/share/waybar/styles
Configs/.local/lib/hyde/waybar.py
```

### Stage 8: Add Rofi menus

Start simple:

```bash
rofi -show drun
rofi -show window
cliphist list | rofi -dmenu | cliphist decode | wl-copy
```

Then add custom scripts for theme selector, wallpaper selector, and emoji/glyph picker.

### Stage 9: Add dynamic theming later

Only after static rice is stable, recreate a Wallbash-like flow:

1. Pick wallpaper.
2. Generate palette using ImageMagick or a palette tool.
3. Write colors to template files.
4. Reload Hyprland, Waybar, Rofi, Kitty, Dunst.

HyDE already does this with its Wallbash scripts. You can study:

```text
~/.local/lib/hyde/wallbash.sh
~/.local/lib/hyde/color.set.sh
~/.local/lib/hyde/theme.switch.sh
~/.local/lib/hyde/wallpaper/cache.sh
```

---

## 34. What to keep from HyDE vs what to simplify

### Keep / learn from

- Hyprland config splitting.
- Keybinding organization by category.
- Consistent app variables: terminal/editor/browser/explorer.
- GTK/Qt/cursor/font consistency.
- Waybar/Rofi visual design.
- Wallpaper/theme separation.
- Backup-before-overwrite habit.
- Logs for installer actions.

### Simplify in your own rice

- Avoid `hyde-shell app` wrapper at first; use direct `exec-once`.
- Avoid dynamic Wallbash at first; use static colors.
- Avoid 120 helper scripts at first; write small scripts only when needed.
- Avoid automatic bootloader edits unless you understand them.
- Avoid updating your own rice by re-running a huge installer.
- Avoid changing login shell automatically; do it manually.

---

## 35. Files most worth reading manually

If you want to truly understand your installed desktop, read these in order:

```text
1. Scripts/install.sh
2. Scripts/install_pre.sh
3. Scripts/pkg_core.lst
4. Scripts/restore_cfg.psv
5. Scripts/restore_cfg.sh
6. Configs/.config/hypr/hyprland.conf
7. Configs/.local/share/hyde/hyprland.conf
8. Configs/.local/share/hypr/variables.conf
9. Configs/.local/share/hypr/startup.conf
10. Configs/.local/share/hypr/defaults.conf
11. Configs/.config/hypr/keybindings.conf
12. Configs/.local/bin/hyde-shell
13. Configs/.local/lib/hyde/theme.switch.sh
14. Configs/.local/lib/hyde/wallpaper/cache.sh
15. Configs/.local/lib/hyde/waybar.py
```

---

## 36. Mental model of HyDE

Think of HyDE as five layers:

```text
Layer 1: OS services
NetworkManager, bluetooth, SDDM, PipeWire, portals

Layer 2: Hyprland session
Hyprland, env vars, startup apps, keybindings, window rules

Layer 3: Desktop components
Waybar, Rofi, Dunst, Kitty, Dolphin, Hyprlock, Wlogout

Layer 4: Theme engine
Wallbash, theme.switch.sh, wallpaper cache, colors.conf, GTK/Qt/Kvantum

Layer 5: HyDE command framework
hyde-shell, hydectl, ~/.local/lib/hyde scripts, Python env/state/cache
```

The black-box feeling comes mostly from layers 4 and 5. The actual window manager layer is understandable once you follow the `source = ...` chain.

---

## 37. Things HyDE changed that affect “normal Arch” behavior

Based on inspected scripts/configs, HyDE may have changed:

- `/etc/pacman.conf`: color, candy, verbose lists, parallel downloads, multilib.
- `/etc/default/grub` or systemd-boot entries: Nvidia DRM modeset and maybe GRUB theme.
- `/usr/share/grub/themes`: optional HyDE GRUB theme.
- `/usr/share/sddm/themes`: HyDE SDDM theme.
- `/etc/sddm.conf.d/the_hyde_project.conf`: SDDM theme config.
- `~/.config/*`: many app configs.
- `~/.local/share/*`: HyDE data, themes, Waybar assets, icons, fonts.
- `~/.local/lib/hyde`: HyDE runtime scripts.
- `~/.local/bin/hyde-shell` and `~/.local/bin/hydectl`.
- login shell: zsh or fish via `chsh`.
- default file manager: Dolphin via `xdg-mime`.
- enabled services: NetworkManager, bluetooth, SDDM.
- added third-party repo: Chaotic AUR, if you accepted it.

---

## 38. Safe way to experiment without breaking HyDE

1. Copy current configs into your own backup:

```bash
mkdir -p ~/hyde-learning-backup
cp -a ~/.config/hypr ~/hyde-learning-backup/hypr
cp -a ~/.config/waybar ~/hyde-learning-backup/waybar
cp -a ~/.config/rofi ~/hyde-learning-backup/rofi
cp -a ~/.config/kitty ~/hyde-learning-backup/kitty
```

2. Use git for your personal rice:

```bash
mkdir -p ~/dotfiles
cd ~/dotfiles
git init
```

3. Copy only the files you understand.

4. After each small change, reload Hyprland:

```bash
hyprctl reload
```

5. Keep a fallback TTY path:

```text
Ctrl + Alt + F2
login
restore config from backup
```

6. Avoid running `./install.sh -r` after you start customizing unless you understand `restore_cfg.psv`.

---

## 39. Quick “where is this feature?” map

```text
Login screen                 SDDM, install_pst.sh, Source/arcs/Sddm_*.tar.gz
Bootloader theme             install_pre.sh, Source/arcs/Grub_*.tar.gz
Main Hyprland entrypoint      ~/.config/hypr/hyprland.conf
HyDE shared Hyprland config   ~/.local/share/hyde/hyprland.conf
Hyprland defaults             ~/.local/share/hypr/defaults.conf
Startup apps                  ~/.local/share/hypr/startup.conf + variables.conf
Keybindings                   ~/.config/hypr/keybindings.conf
Monitor config                ~/.config/hypr/monitors.conf
User overrides                ~/.config/hypr/userprefs.conf
Theme variables/colors        ~/.config/hypr/themes/*.conf
Generated config              ~/.local/state/hyde/hyprland.conf
Waybar                        ~/.config/waybar + ~/.local/share/waybar + waybar.py
Rofi                          ~/.config/rofi + rofilaunch.sh/rofiselect.sh
Notifications                 ~/.config/dunst + dunst
Terminal                      ~/.config/kitty
Wallpaper                     wallpaper.sh + wallpaper/cache.sh + theme.switch.sh
Dynamic colors                wallbash.sh + wallbash configs
Lock screen                   hyprlock.conf + hyprlock.sh
Logout menu                   wlogout + logoutlaunch.sh
Shell                         ~/.zshenv, ~/.config/zsh, ~/.config/fish, starship
Fonts                         restore_fnt.sh + Source/arcs/Font_*.tar.gz
Cursor                        Bibata archive + variables.conf
Backups                       ~/.config/cfg_backups
Installer logs                ~/.cache/hyde/logs
```

---

## 40. Final summary

HyDE is a complete opinionated Hyprland desktop distribution for Arch-like systems. It installs a package stack, modifies some system configuration, copies a large dotfile tree, enables services, installs themes/fonts/cursors, and provides a helper-command framework (`hyde-shell`) that makes the desktop dynamic.

To recreate it as your own rice, focus on this order:

1. Understand the Hyprland source chain.
2. Build a minimal direct Hyprland setup without `hyde-shell`.
3. Add Waybar, Rofi, Dunst, Kitty, Hyprlock, and wallpaper one at a time.
4. Recreate the visual style statically.
5. Add dynamic Wallbash-like automation only after the static rice feels transparent.

The beautiful HyDE look comes from consistent theming across every layer. The black-box feeling comes from having all those layers installed at once. Rebuilding it layer by layer will give you the same rice intuition without losing control of your OS.
