# Changelog

All notable changes to **kiro-river** are documented here.
Format: one dated entry per day (`YYYY.MM.DD`), newest first.

## 2026.12.21

### What Changed
- **Super+Ctrl+Space opens the Variety wallpaper selector**, the same key as on ohmychadwm, every X11 TWM
  and the full desktops (Erik: "should be on all wayland"). Alt+W no longer opens it: Super+Ctrl+Space is the
  only selector key now. Ctrl+Alt+W (fastfetch-tweak-tool) is unchanged.
- `riverctl map normal $mod+Control Space`.

### Files Modified
- `etc/skel/.config/river/init`
- `etc/skel/.config/river/keybindings.txt`

## 2026.12.20

### What Changed
- **Super+Ctrl+Shift+G opens the Gaming Tweak Tool.** The key runs `gaming-tweak-tool`; when the paid Premium is installed the same command opens Premium. It sits next to Super+Ctrl+S (kiro-keybindings) and is listed in the keybindings cheatsheet.

### Technical Details
- Added in the same syntax as the existing `kiro-keybindings` (Super+Ctrl+S) binding, directly after it; no existing Super+Ctrl+Shift+G binding was present. Cheatsheet line: `super + ctrl + shift + g  gaming-tweak-tool (Steam, GameMode, game tweaks)`.

### Files Modified
- `etc/skel/.config/river/init`, `etc/skel/.config/river/keybindings.txt`

## 2026.12.06

### What Changed
- **Screenshots and screen sharing go through the wlroots portal.** river ships no portal config, so
  xdg-desktop-portal picked any backend that lists river, and the Hyprland portal won the screenshot and
  screen-cast slot. That portal needs Hyprland and crashed under river (riker desktop test 2026-12-06).
- **Brightness keys only change the screen.** `brightnessctl` now runs with `-c backlight`. Without it, it takes the first device it finds, and on a PC without a screen backlight that is a keyboard LED (picard: the caps-lock light). Found by the new `bright:` check of the desktop test (2026-12-06, picard, en_US).

### Technical Details
- New `etc/xdg/xdg-desktop-portal/river-portals.conf`: `default=gtk`, ScreenCast and Screenshot `wlr`,
  Inhibit `none`: the same choice as scroll's `scroll-portals.conf`. GlobalShortcuts and InputCapture `none` too:
  gtk has neither, so 26.12-11 still started the Hyprland portal for them (riker); with both set only the gtk and
  wlr portals run and nothing crashes at logout. `/etc/xdg` so a future river package file in
  `/usr/share` does not clash; xdg-desktop-portal reads `/etc/xdg` first. Both portals are already in the
  recipe's depends.
- The two `riverctl map … XF86MonBrightness*` lines.

### Files Modified
- `etc/xdg/xdg-desktop-portal/river-portals.conf` (new)
- `etc/skel/.config/river/init`

## 2026.12.05

### What Changed
- **The keyboard layout picked in the installer is used.** Before, the edition always started on US + Belgian (`us,be`), so a user who picked e.g. Belgian or German in Calamares typed US until Alt+Shift. On Belgian AZERTY, Super+1..9 now switch tags (tested on picard: Super+2 did nothing).
- **App menu: leftwm's** (Erik, same as labwc/mango): Super+D, Super+Space and Super+F11/F12 open rofi with leftwm's `launcher2.rasi` look, and the bar gets an app-menu icon at top left that opens the same menu.
- **Floating rules work**: they were written `rule-add float -app-id x` (river wants the matchers first), so river refused them with "too many arguments" and nothing floated. blueman-manager, nm-connection-editor and mpv float now; pavucontrol tiles (Erik).
- **The terminal is transparent** (Erik): Super+Return, Super+T, Ctrl+Alt+Return and Ctrl+Alt+T start `alacritty -o window.opacity=0.85`. river has no window opacity of its own, and on a KiroTux install there is no Kiro alacritty config (`kiro-dot-files` is not on those ISOs), so the terminal was opaque.
- **Super+Shift+R reloads the river config** (Erik: the reload key, the same as on the other editions; river had none). It runs `init` again with `KIRO_RIVER_RELOAD=1`: keys, rules and settings are applied again, the autostart and rivertile are not started a second time, and a notification says "Config reloaded".
- **Terminal keys start plain `alacritty` again** (Erik): `-o window.opacity=0.85` overrode the user's own alacritty config, so an opacity chosen in alacritty-tweak-tool would be ignored. The see-through default now comes from `/etc/alacritty/alacritty.toml` in kiro-system-files, which alacritty reads only when the user has no config.
- **Super+Ctrl+L opens the lock-screen wallpaper picker (archlinux-betterlockscreen), as on every X11 edition; it
  no longer locks** (Erik: the same key on all systems, never a lock). Locking: archlinux-logout (Lock) or idle
  (hypridle). keybindings.txt says "Lock-screen wallpaper (archlinux-betterlockscreen)".
- **The app menu highlights the selected entry** (Erik: amber). leftwm's launcher2 theme colours it with `@sa`,
  which colors.rasi did not define: rofi warned on every start and drew no highlight.

### Technical Details
- `kiro-river-session` replaces the untouched shipped `riverctl keyboard-layout … "us,be"` line in `~/.config/river/init` with the layout (+ `-variant`) from `/etc/vconsole.conf`; written back with `cat` so `init` keeps its +x bit.
- `init` reads the first layout of its own keyboard-layout line: `be` maps the tags on `ampersand eacute …` (+ `agrave` for all tags), anything else on 1..9. Binding both sets is not safe: on QWERTY Shift+7 gives `&`.
- Only an `init` with the new tag loop gets the installer layout: an older `init` maps the tags on 1..9 only and would lose them on `be`, so an existing user stays on `us,be` until `skell`.
- The super+ctrl+L line runs archlinux-betterlockscreen instead of loginctl lock-session; the comment about the
  hypridle lock path is replaced. Existing users keep their seeded config until skell.
- colors.rasi: `sa: #ffb30033` (the existing `bga` amber). Checked on picard (labwc): amber block on the selected entry.

### Files Modified
- `usr/bin/kiro-river-session`, `etc/skel/.config/river/init`, `etc/skel/.config/river/rofi/` (new: `launcher2.rasi`, `colors.rasi` from kiro-leftwm), `etc/skel/.config/waybar/config-river.jsonc`
- `etc/skel/.config/river/init`, `etc/skel/.config/river/keybindings.txt`
- `etc/skel/.config/river/rofi/colors.rasi`

## 2026.12.03

### What Changed
- **The new ohmychadwm keys** (MASTER_TODO P2 "Wayland keybindings", added in the twin first): 8 (super+K is focus-view previous here) new binds:
  super+shift+F/B/N/M files, browser, editor, spotify; super+ctrl+A volume control; super+ctrl+shift+A AI agent
  (`claude` in alacritty); super+ctrl+L lock through hypridle; alt+volume keys 1%; XF86AudioMicMute. Only where free,
  never overwriting. `keybindings.txt` updated. Tested: real key presses on picard (wtype) as a second user: super+shift+F/B/N, super+ctrl+A, super+ctrl+shift+A,
  alt+volume 1%, mic mute and super+ctrl+L (hyprlock) all work.
- New testing twin `kiro-river-nemesis` (opt-in, not on any ISO), cloned with full history from
  production `f6d3f27`. First change: a "Kiro River" login entry that gives a user without the config
  (made before the edition was installed, or a deleted folder) Kiro's river config;
  without ~/.config/river/init, river-classic starts with no keybindings: the user is stuck.

### Technical Details
- `usr/bin/kiro-river-session`: `kiro-seed-config .config/river .config/waybar/config-river.jsonc` (kiro-system-files, guarded),
  then `exec river "$@"`. `usr/share/wayland-sessions/kiro-river.desktop` runs it.
- Upstream `/usr/share/wayland-sessions/river.desktop` hidden with `NoDisplay=true`: `usr/bin/kiro-river-hide-upstream-session`, re-run by
  `usr/share/libalpm/hooks/kiro-river-hide-upstream-session.hook` after river upgrades; the recipe's `.install`
  hides on install/upgrade and removes the line on uninstall (pattern of the Hyprland editions).

- The wrapper exports `DESKTOP_SESSION=river`: SDDM sets it to the entry's file name (`kiro-river`), and Kiro's
  scripts key on the plain name (polybar's `launch.sh` chooses the bar by it, the rofi powermenus log out by it). Found
  on picard: the real login as a second user started river without its bar; with the export the bar comes up.

- 26.12-02 on picard: real login as a second user without the config, river, rivertile and waybar up.
### Files Modified
- `usr/bin/kiro-river-session`, `usr/bin/kiro-river-hide-upstream-session` (new)
- `usr/share/wayland-sessions/kiro-river.desktop`, `usr/share/libalpm/hooks/kiro-river-hide-upstream-session.hook` (new)
- `CLAUDE.md`, `README.md`, `CHANGELOG.md`

## 2026.11.01

### The waybar clock follows the system language

**What Changed.** The clock in the bar showed English day and month names ("Sun 01 Nov") on every system, whatever language was chosen. It now uses the system's date format, so a French system shows "dim. 01 nov.". Found in the KiroTux language test on a French and a Japanese install.

**Technical Details.** waybar formats the clock with C++ `std::format`, which ignores the locale for `%a`/`%b` unless the format carries the `L` flag: `{:%a %d %b  %H:%M}` → `{:L%a %d %b  %H:%M}`. waybar takes the language from `LC_TIME`, which Calamares writes from the region chosen at install. Tested live on a wayfire install: `L` + `LC_TIME=fr_FR.UTF-8` gave "dim. 01 nov.", either one alone stayed English. Only `/etc/skel` changes, so existing users keep their own `~/.config/waybar` (run `skell` or add the `L` by hand).

**Files Modified.** `etc/skel/.config/waybar/config-river.jsonc`, `CHANGELOG.md`

## 2026.10.23

### What Changed

- **Variety + recolour works on every wallpaper, with the right colours.** Same two fixes as kiro-wayfire 26.10-12:
  - The theme now uses **pywal16** (`python-pywal16`), the maintained fork of pywal. The old pywal 3.3 (archived
    upstream) gave up on flat wallpapers with few colours and then nothing was recoloured (about 1 in 25 Variety
    wallpapers). `set-theme.sh` is unchanged.
  - Alt+Shift+N, Alt+Shift+P, Alt+Shift+T and Alt+Shift+F wait 3 seconds instead of 1 before asking Variety for the
    new wallpaper: after 1 second Variety could still report the previous one, so the colours lagged one wallpaper
    behind. New installs only; existing users can change `sleep 1` to `sleep 3` in their `~/.config/river/init`.

### Technical Details

- pywal 3.3's imagemagick backend needs 16 distinct colours and exits 1 when it can't find them; `set-theme.sh` runs
  under `set -e`, so it stopped before waybar and the borders. The package dependency (KIRO-PKG-BUILD-APPS
  PKGBUILD) moves to `python-pywal16`, built from its AUR recipe into nemesis_repo. It `provides`/`conflicts`
  `python-pywal`, so an update replaces the old package. Both fixes were tested on wayfire on bare metal.

### Files Modified

- `etc/skel/.config/river/init`

## 2026.10.10

### What Changed
- Source repo moved from `~/KIROTUX/kiro-river` to `~/KIRO/kiro-river` and its recipe to `~/KIRO-PKG-BUILD-APPS/kiro-river`: ATT installs it from nemesis_repo, so it is a Kiro package, not KiroTux-only. Paths and links in the docs follow. The package itself is unchanged.

### Files Modified
- `CLAUDE.md`, `CHANGELOG.md`

## 2026.09.05

### What Changed
- **Print now leaves a file behind.** The screenshot binds ran `grim … | wl-copy`, which put the
  image on the clipboard and nowhere else — no file, no notification, so the key looked dead next to
  chadwm's scrot bind that writes into `~/Pictures`. Both binds now call the shared
  `kiro-screenshot region` / `kiro-screenshot screen`, which saves a timestamped PNG in
  `~/Pictures/Screenshots`, still copies to the clipboard, and notifies with a thumbnail.

### Technical Details
- The helper is `/usr/bin/kiro-screenshot`, shipped by `kiro-wayland-dotfiles` — already a dependency
  of this package. The same clipboard-only line had been copy-pasted into twelve editions, so it now
  lives in exactly one place instead of being fixed twelve times.
- `river/init`: `riverctl map normal None Print spawn "kiro-screenshot region"` — double-quoted to
  match the existing `spawn "rofi -show drun"` convention for commands that take an argument.
- **Build `kiro-wayland-dotfiles` first**: it provides the binary this edition's binds call.

### Files Modified
- `etc/skel/.config/river/init`
- `etc/skel/.config/river/keybindings.txt`

## 2026.07.09

### README: correct waybar file + drop shared files it no longer ships

**What Changed**
- "What it ships" listed waybar `config.jsonc`/`style.css`/`colors.css`, `mako/config` and
  `hypr/{hyprlock.conf,hypridle.conf}`. This package ships only `waybar/config-river.jsonc`; the
  waybar `style.css`/`colors.css`, notifications (`mako`) and the hyprlock/hypridle lock come from
  the shared `kiro-wayland-dotfiles` base (2026.06.30 extraction). README corrected.

**Files Modified**
- `README.md`

## 2026.07.07

### Keyboard: US default + Alt+Shift layout toggle

**What Changed**
- Flipped the layout order `be,us` → **`us,be`**: US QWERTY is now the default at login, Belgian AZERTY the secondary layout.
- Added **`grp:alt_shift_toggle`** to the xkb options (now `grp:alt_shift_toggle,compose:caps`) so **Alt+Shift** switches `us`↔`be`. Before, the second layout was loaded but had no switch key — unreachable.

**Technical Details**
- `grp:alt_shift_toggle` matches the CachyOS Calamares reference (`keyboard/Config.cpp` defaults the group switcher to it when a second layout exists). `compose:caps` (Caps = Compose) unchanged. Set on `riverctl keyboard-layout`'s positional layout arg + `-options` in `init`.

**Files Modified**
- `etc/skel/.config/river/init`

## 2026.07.02

### What Changed
- **Moved `/etc/dconf/profile/user` + `/etc/dconf/db/local.d/00-kiro.conf` to
  `kiro-wayland-dotfiles`.** All 9 Kiro Wayland editions had shipped identical copies of these
  files, which conflicted in pacman whenever two editions were installed on the same machine.
  Settings unchanged — now owned once in the shared package (already a dependency here).

### Files Modified
- `etc/dconf/` (removed, moved to `kiro-wayland-dotfiles`)

## 2026.07.01

### What Changed
- **Added Variety wallpaper-rotator autostart + keybinds.** `variety` (configured by
  `kiro-variety-config`) now autostarts alongside the existing static `swaybg` wallpaper. Ported
  the ohmychadwm `keybindings.txt` scheme (alt+N/P/T/F/arrows/Up/Down/W): next/previous/trash/
  favorite/pause/resume/selector, plus alt+shift+N/P/T/F/U combos that also trigger this edition's
  `set-theme.sh` pywal recolor (waybar + live `riverctl` border colours). `variety` +
  `kiro-variety-config` added to `depends=()`.

### Technical Details
- riverctl's `spawn` already runs its argument through the user's shell, so the recolor combos are
  single-quoted directly (matching the existing screenshot binds) rather than manually wrapped in
  an extra `sh -c` — an earlier draft over-wrapped this and was corrected.
- Verified no existing bare-Alt binds collided with alt+n/p/t/f/w/arrows before adding (only
  `Control+Alt` combos existed on those keys).

### Files Modified
- [etc/skel/.config/river/init](etc/skel/.config/river/init)
- [etc/skel/.config/river/scripts/autostart.sh](etc/skel/.config/river/scripts/autostart.sh)
- [etc/skel/.config/river/keybindings.txt](etc/skel/.config/river/keybindings.txt)
- [../KIROTUX-PKG-BUILD/kiro-river/PKGBUILD](../KIROTUX-PKG-BUILD/kiro-river/PKGBUILD)

## 2026.06.30

### What Changed
- **Moved shared dotfiles into the new `kiro-wayland-dotfiles` base** — mako, hyprlock/hypridle,
  and the waybar `colors.css`/`style.css` now come from that package (resolves the cross-edition
  file conflict, e.g. kiro-hyprland ↔ kiro-river both owning `~/.config/mako/config`). This edition
  now ships only its `waybar/config-<wm>.jsonc` and launches `waybar -c` against it.
- **Initial config package** for the Kiro river edition — the classic dwm/xmonad-style dynamic
  tiler of the KIROTUX Wayland line. Ships the same waybar + mako + swaybg shell as kiro-hyprland,
  so the look and feel match; the SUPER keybind grammar is ported onto river's tag-based vocabulary.
- **Ships river-classic** (the dynamic-tiling river with `riverctl`/`rivertile`), explicitly NOT
  the new compositor-only `river` 0.4+ (they file-conflict on `/usr/bin/river`).
- **Native waybar tags** — river's `river/tags`/`river/window` modules give real tag pills (the
  best native waybar integration in the line; wayfire had to fall back to `wlr/taskbar`).
- **pywal theming** — one wallpaper drives every colour: `set-theme.sh` runs pywal at login and
  fans the palette out to waybar, mako, and river's borders (applied live via `riverctl`).
- **Fixed waybar appearing ~25s late at login** — the bar process started on time but its window
  only painted after a long stall. Cause: waybar (GTK) was spawned concurrently with the dbus
  environment setup and blocked on the at-spi accessibility bus before drawing. Now spawned as
  `GTK_A11Y=none waybar`, which skips the a11y bus it never uses, so the bar paints immediately.

### Technical Details
- `etc/skel/.config/river/init` is the executable config (`chmod +x`, preserved by `cp -a` in
  `package()`) — river's config + autostart fused in one `riverctl` shell script (the Wayland
  line's closest fit to ohmychadwm's `run.sh`). Holds keybinds, the tags loop, appearance, window
  rules, and starts `rivertile`. Session autostart is split into `scripts/autostart.sh`
  (`riverctl spawn …`).
- Keybinds in river vocabulary: app launchers (CTRL+ALT + SUPER+F1..F12), `focus-view next/previous`,
  `swap`, `zoom`, `send-layout-cmd rivertile main-ratio/main-count`, and the dwm-style **tags**
  (Super+1..9 = `set-focused-tags`, a window can hold several tags). `kiro-keybindings` on SUPER+CTRL+S.
- **Layout = rivertile** (built into river-classic) — zero build. `wideriver` (dwm/xmonad layouts)
  is the documented upgrade and would be the line's first `nemesis_repo` build.
- **Shell ported from kiro-hyprland** — waybar with native river modules; `mako/config` + `style.css`
  carry Tokyo Night defaults, overwritten at login by pywal.
- **Lock pipeline** = hyprlock + hypridle, reusing kiro-hyprland's `hyprlock.conf` + the
  betterlockscreen blur cache (matches kiro-wayfire/kiro-sway for cross-edition consistency).
- Everything from `extra` — **nothing built into `nemesis_repo`** (with rivertile).

### Files
- `etc/skel/.config/river/init` (+x) + `scripts/{autostart.sh,set-theme.sh,import-gsettings.sh}` (+x)
- `etc/skel/.config/river/{keybindings.txt,bg/kiro.jpg}`
- `etc/skel/.config/waybar/{config.jsonc,style.css,colors.css}`
- `etc/skel/.config/mako/config`
- `etc/skel/.config/hypr/{hyprlock.conf,hypridle.conf}`
- `README.md`, `CLAUDE.md`, `up.sh`, `setup.sh`, `.gitignore`, `kiro.jpg`

### Not yet verified
- The `init` is **not validated on a real river-classic boot** (not installed on the build box) —
  run it on a real river session before/at first ISO test, same caveat niri/wayfire/sway carried.
  Confirm the `riverctl rule-add`, `keyboard-layout`, and `input "*touchpad*"` syntax against the
  installed river-classic version.
- `kiro-keybindings` / `/kiro-create-keybindings` still need **river** added to their WM-detection
  table (known gap, same one Hyprland/niri/wayfire/sway hit).
