# Dotfiles: Sway Desktop Environment

A complete keyboard-driven desktop setup for Arch Linux featuring the Sway Wayland compositor, Waybar status bar, and productivity-focused applications. Theming is deliberately minimal: two original colorschemes, both built from scratch for this repo (neither is a port), each with full sway/waybar/mako/wofi/swaylock/kitty/vim coverage. **[Litho](swaywm/litho/README.md)** (strictly grayscale, stark and high-contrast, poster-like), and **[Verdigris](swaywm/verdigris/README.md)** (the one full-color family, an oxidized-copper/patina palette).

## Disclaimer

Some of the code in this repo, scripts in particular, was written with AI assistance. Read through anything you plan to use before running it, and adjust it to fit your own setup rather than copying it blindly.

## Screenshots

Desktop and vim, Litho Dark and Verdigris Dark side by side.

![Desktop, Litho Dark](img/screenshots/litho_dark_desktop.png)
![Vim, Litho Dark](img/screenshots/litho_dark_vim.png)
![Desktop, Verdigris Dark](img/screenshots/verdigris_dark_desktop.png)
![Vim, Verdigris Dark](img/screenshots/verdigris_dark_vim.png)

## Components

**Core Desktop (all Wayland-native)**
- **Window Manager**: Sway (i3-compatible Wayland compositor)
- **Status Bar**: Waybar
- **Launcher / Menus**: Wofi (app launcher, power menu, clipboard picker)
- **Terminal**: Kitty
- **Notifications**: Mako
- **Lock Screen**: Swaylock (plain wallpaper, theme-colored indicator ring matching whichever of the two colorschemes is active: accent typing, warning-color verifying, red wrong password, purple/violet Caps Lock) with swayidle (auto-lock, lock on suspend). Uses vanilla swaylock; blur/clock require the swaylock-effects fork instead.
- **Clipboard**: cliphist + wl-clipboard (history picker bound to Alt+h)
- **Screenshots**: swayshot (full screen / window / region)
- **Secrets**: gnome-keyring (Secret Service D-Bus API — credential storage for Chrome and the Nextcloud client), bootstrapped at session start and exposed through `xdg-desktop-portal-gnome` per `xdg-desktop-portal/sway-portals.conf`
- **Privilege Prompts**: polkit-gnome (no agent runs by default outside a DE like GNOME/KDE, so sway needs one explicitly)
- **Shell**: ZSH with modular configuration

**Waybar modules**
- Workspace switcher (only occupied workspaces shown)
- MPD now-playing (hidden when nothing is queued; click to play/pause)
- Idle inhibitor, CPU, memory, backlight (scroll to adjust)
- PulseAudio/PipeWire volume (click to mute, scroll to adjust)
- Network (SSID + signal strength, IP in tooltip)
- Keyboard layout (gb/us, click to switch), battery, system tray, clock with calendar

**Applications**

Deliberately terminal-first: a 2026 pass dropped most GUI apps that had a
workable TUI/CLI/terminal-native equivalent (file manager, editor, calculator,
media/document/image viewers, archive tool, file transfer), in favor of
lighter tools with little to no desktop-environment baggage. GUI apps stay
where there's no sensible terminal equivalent (browsers, Nextcloud sync).

- **Web Browsers**: Firefox, Firefox Developer Edition, Google Chrome, Tor Browser
- **File Manager**: ranger, with image previews; opens files via `ranger/rifle.conf`'s handlers below
- **Text Editor**: vim (native packages, `vim/pack`)
- **Music**: MPD + ncmpcpp + mpc
- **Video / Audio**: mpv
- **Documents**: zathura (PDF, djvu)
- **Images**: swayimg — floats at the real image size rather than tiling fullscreen (see the `for_window` rule in `swaywm/sway/config`); its own `size = image` config option doesn't work reliably, so `rifle.conf` passes `--size` explicitly, detected via ImageMagick's `identify`
- **Archives**: atool
- **Ad-hoc File Transfer**: magic-wormhole (peer-to-peer, no account)
- **Scanning**: simple-scan
- **Calendar / Calculator**: gsimplecal, qalc (from libqalculate)
- **Cloud Sync**: Nextcloud client
- **IRC**: ii + stunnel + multitail (see `bin/irc`, `bin/ii-sway`)
- **Email**: offlineimap (IMAP → local Maildir sync) + mutt (reads the Maildir, no IMAP of its own) + msmtp (sending), OAuth2 via ortie. See [Email Setup](#email-setup) below, and [the most recent writeup of this setup](https://okubax.co.uk/2026/11/17/keeping-offline-mail-sync-honest-about-oauth-tokens/) on how the pieces fit together.

**Theming**
- **Colorscheme**: [Verdigris](swaywm/verdigris/README.md) (default), dark and light variants, an original oxidized-copper/patina palette, applied consistently across sway, waybar, mako, wofi, swaylock, kitty, mutt, and vim. Switch everything except vim at once with `verdigris-theme dark|light|toggle` (installed to `~/bin`, see `bin/verdigris-theme`; mutt and kitty get approximated to the nearest colors each supports: true hex for kitty, nearest xterm 256-color for mutt), or set `vim` independently via its own colorscheme command.
- **Alternative theme**, same full coverage and shape as Verdigris: one original, strictly grayscale scheme:
  - [Litho](swaywm/litho/README.md): a small set of flat plates with big jumps between them, extremes (`#000000`/`#FFFFFF`) reserved for bg/fg/accent. Stark and poster-like. `litho-theme dark|light|toggle`.

  Both families are **dark/light only**, with no dusk variant. Only one theme *family* drives sway/mako/waybar/wofi's chrome at a time; whichever `<family>-theme` script ran most recently rewrites the shared include paths to point at itself, and rewrites kitty's `include` and mutt's `source` line to match. vim is unaffected: its variants sit side by side as an ordinary flat colorscheme option, so vim can be on a different family than the rest of the desktop.
- **Firefox**: the same two families, applied to browser chrome (toolbar,
  tabs, urlbar, menus) via `userChrome.css`/`userContent.css` rather than a
  WebExtension theme, so it works on a manually-installed, unpackaged build
  without enabling unsigned extensions. See
  [`firefox/README.md`](firefox/README.md). Generated by
  `bin/gen-browser-themes.py` from the same palettes as everything else;
  no separate switcher, the two `<family>-theme` scripts below also cover
  this (restart Firefox to see a switch take effect).
- **Wallpaper**: generated with `bin/scheme_wallpaper.py`, built around each family's role-based palette (`bg`/`fg`/`accent`/...), the same roles each `palette.md` already documents. Desktop wallpapers and swaylock backgrounds for both ship pre-generated in `img/wallpapers/`.
- **GTK**: Adwaita, set via `gtk-3.0`/`gtk-4.0` `settings.ini` (`gtk-theme-name=Adwaita`, `gtk-icon-theme-name=Adwaita`, `gtk-cursor-theme-name=Adwaita`), independent of which of the two colorschemes above is active
- **Qt**: Fusion style + Adwaita icon theme via qt5ct/qt6ct (`QT_QPA_PLATFORMTHEME=qt5ct`)
- **Icons / Cursors**: Adwaita (`adwaita-icon-theme`)
- **Theme Tools**: nwg-look for GTK3/4 theme management

## Installation

### Prerequisites
Arch Linux (other distributions require package name adjustments)

### Quick Setup
```bash
git clone https://github.com/okubax/dotfiles.git ~/dotfiles && ~/dotfiles/bootstrap.sh
```

### Manual Installation
```bash
git clone https://github.com/okubax/dotfiles.git ~/dotfiles
cd ~/dotfiles
./bootstrap.sh status   # See what will be linked
./bootstrap.sh link     # Create the symlinks (default command)
```

**The theme system needs one manual fix after cloning.** GTK CSS's `@import`
doesn't expand `~` or `$HOME`, so `swaywm/waybar/style.css` and
`swaywm/wofi/style.css` each carry a placeholder absolute path
(`/home/YOUR_USERNAME/dotfiles/...`) that's shared by both theme
families, and which family's subdirectory it resolves into just depends on
which `<family>-theme` script last ran. Edit both `@import url(...)`
lines to point at wherever you actually cloned this repo. Waybar will fail
to start (CSS parse error) until you do.

## Required Packages

### Essential
```bash
sudo pacman -S sway waybar mako swaylock swayidle wofi wl-clipboard cliphist kitty zsh ranger vim
sudo pacman -S brightnessctl playerctl ttf-cascadia-code ttf-jetbrains-mono-nerd noto-fonts noto-fonts-emoji
sudo pacman -S adwaita-icon-theme gnome-themes-extra                 # GTK/Qt widget theme, independent of the two sway colorschemes
sudo pacman -S gnome-keyring xdg-desktop-portal xdg-desktop-portal-gnome polkit-gnome   # secrets, portals, privilege-prompt agent - sway has none of these by default
```

### Optional
```bash
sudo pacman -S mpd mpc ncmpcpp pipewire pipewire-pulse wireplumber   # Music / audio
sudo pacman -S mpv zathura zathura-pdf-poppler swayimg imagemagick   # Video/audio, PDF/djvu, images (imagemagick's `identify` sizes swayimg's window correctly - see ranger/rifle.conf)
sudo pacman -S atool magic-wormhole simple-scan                      # Archives, ad-hoc file transfer, scanning
sudo pacman -S gsimplecal libqalculate                               # Calendar, calculator (qalc)
sudo pacman -S qt5ct qt6ct nwg-look                                  # Theme management tools (set Qt style to Fusion in qt5ct/qt6ct)
sudo pacman -S nethogs pacman-contrib trash-cli                      # netusage / sweep helpers
sudo pacman -S python-pillow python-numpy                            # scheme_wallpaper.py
sudo pacman -S offlineimap mutt msmtp pass w3m urlview                # Email (see Email Setup); OAuth2 accounts also need ortie (AUR/github.com/pimalaya/ortie)
yay -S multitail sway-audio-idle-inhibit-git                         # AUR (swayshot ships in bin/, deployed by bootstrap.sh - no separate install)
```

## Commands

```bash
./bootstrap.sh                 # Link all configs (default command)
./bootstrap.sh status          # Show LINKED / WRONG / CONFLICT / MISSING per entry
./bootstrap.sh check           # Drift check: warn about live symlinks missing from the map
./bootstrap.sh unlink          # Remove the symlinks it manages
./bootstrap.sh --dry-run       # Preview actions without changing anything
./bootstrap.sh --force         # Replace existing files without keeping a backup
./bootstrap.sh --quiet         # Only print warnings and errors
./bootstrap.sh help            # Full usage
```

`link` is the single source of truth for what gets symlinked; run `check` after
adding a new dotfile to confirm the map still matches reality.

```bash
litho-theme dark|light|toggle|status            # Switch the whole desktop to Litho
verdigris-theme dark|light|toggle|status        # Switch the whole desktop to Verdigris
```

## Post-Installation

1. Set ZSH as default shell: `chsh -s $(which zsh)`
2. Log in on tty1. `zsh/zprofile` starts Sway automatically (or run `sway` manually)
3. Fix the two theme-system `@import` placeholder paths described above under Installation
4. Machine-local secrets (API keys etc.) go in `~/.zshrc.local`, which is sourced by `zsh/zshrc` but not tracked here

## Configuration

### Key Files
- **Sway**: `swaywm/sway/config`
- **Waybar**: `swaywm/waybar/config` + `swaywm/waybar/style.css`
- **Mako**: `swaywm/mako/config`
- **Wofi**: `swaywm/wofi/config` + `swaywm/wofi/style.css`
- **Swaylock**: `swaywm/swaylock/config`
- **Terminal**: `kitty/kitty.conf`
- **Vim colorscheme**: set near the bottom of `vimrc`
- **Verdigris theme**: `swaywm/verdigris/` (see its own [README](swaywm/verdigris/README.md) for how the dark/light switch is wired, and how both theme families coexist)
- **Litho theme**: `swaywm/litho/README.md`
- **Shell**: `aliases/aliases*`
- **ZSH**: `zsh/config/`
- **Email**: `offlineimap/offlineimap.conf` + `offlineimap/offlineimap.py`, `msmtp/msmtprc`, `mutt/muttrc` + `mutt/account.*` + `mutt/mailcap` + `mutt/colors/`, `urlview` (see [Email Setup](#email-setup))

### Directory Structure
```
~/dotfiles/
├── bootstrap.sh         # Symlink manager (link/unlink/status/check)
├── aliases/             # Shell aliases (system/dev/personal/scripts)
├── bin/                 # Custom scripts (see below)
├── ii/                  # ii IRC credentials template
├── img/wallpapers/      # Desktop + swaylock wallpapers, both themes
├── kitty/               # Terminal config (colors/ has both themes' flavors)
├── mpd/                 # Music Player Daemon
├── msmtp/               # Email sending (generic 2-account example, see Email Setup)
├── mutt/                # Email client (generic 2-account example, see Email Setup)
├── ncmpcpp/             # Music player client
├── offlineimap/         # Email IMAP->Maildir sync (generic 2-account example, see Email Setup)
├── ranger/              # File manager
├── startpage/           # Browser start page
├── swaywm/              # Sway, Waybar, Mako, Swaylock, Wofi configs
│   ├── litho/           # Litho colorscheme (grayscale): dark/, light/ (each with a KDE .colors file too), active -> one of them
│   └── verdigris/       # Verdigris colorscheme (full color): dark/, light/ (each with a KDE .colors file too), active -> one of them
├── systemd/user/        # offlineimap-sync.{service,timer} (periodic mail sync)
├── vim/                 # Editor configuration (native packages; colors/ has both themes)
└── zsh/                 # Shell configuration
    └── config/          # Modular ZSH configs
```

`swaywm/{litho,verdigris}/` are deliberately **not** in
`bootstrap.sh`'s symlink map, since sway/mako/waybar/wofi reference whichever
family is active directly at
`~/dotfiles/swaywm/{litho,verdigris}/...` rather than
through a `$HOME` symlink, so both only work correctly if the repo is
cloned to `~/dotfiles` (as the Installation section above does).

### Adding a dotfile / keeping the map honest
The symlink map lives in a single `LINKS` block inside `bootstrap.sh`. When you
add a new config, drop the file in the repo, add one `repo/path|$HOME/path` line
to that block, then run `./bootstrap.sh check`. It compares the map against the
symlinks actually present in `$HOME` and flags anything missing (so the map can
never silently drift from reality), plus any map entry whose repo source is gone.
Follow with `./bootstrap.sh link` to create the new symlink.

### Notable Scripts in `bin/`
- `litho-theme`: switch the whole desktop between Litho Dark and Light in one command
- `verdigris-theme`: switch the whole desktop between Verdigris Dark and Light in one command
- `scheme_wallpaper.py`: wallpaper generator for both themes' role-based palettes
- `irc` / `ii-sway`: manage the ii IRC client and its Sway/wofi integration
- `deploy_websites.sh` / `godaddy-server-backup.sh`: static site deployment and full server-home backup (configured via config file/env vars)
- `btrfs-snapshot-backup.sh` / `borg-system-backup.sh`: btrfs snapshot+send backups and Borg full-system backups
- `filesearch.py`: file search tool
- `sysglance.sh`: system overview at a glance (host/CPU/memory/GPU/storage/network/power)
- `space-report.sh`: disk usage (top dirs/files) plus installed-package sizes (repo vs AUR)
- `netusage`: who's using the network, overall and live up/down, plus per-process rates (via nethogs)
- `sweep`: safe cleaner for caches, trash, the offlineimap sync log (kept to the last day by its own line timestamps), journal, and pacman cache (dry-run by default; system parts use sudo)
- `mailsync`: start/stop offlineimap-sync on demand instead of it running continuously from login/boot (see Email Setup below)
- `news_reader.py`: terminal RSS reader

## Email Setup

`offlineimap/`, `msmtp/`, and `mutt/` ship a generic **2-account example**
(one Gmail-style OAuth2 account, one plain-username/password IMAP account)
rather than real account wiring. Fill in your own account(s) and delete
whichever pattern you don't need.

- **offlineimap** pulls mail down from IMAP into a local Maildir under
  `~/.mail`. It never talks to mutt or msmtp directly. It's purely the
  sync step.
- **mutt** only ever reads that local Maildir; it has no IMAP code path of
  its own and needs no OAuth2 setup. Switching between the example's two
  accounts is done per-account via `account.<name>` files sourced by both a
  `folder-hook` (fires on navigating into that account's folder) and an
  `<f2>`/`<f3>` macro (syncs, switches, and opens the inbox in one step).
- **msmtp** handles sending, picked explicitly with `-a <account>` from
  each `account.<name>`'s `sendmail` line (not From-header auto-detection),
  since the active account is already known from whichever folder-hook
  last fired.
- **Clicking links**: `mutt/mailcap` renders HTML mail as text via w3m
  (`auto_view text/html`) instead of a bare attachment line, crucially
  with `-o display_link_number=1`, since plain `w3m -dump` shows link text
  but drops the actual URL, which would leave nothing for the next step to
  find. `\cb` (`index`/`pager`) pipes the current message to `urlview`
  (config at repo root; `pipe_decode = yes` so it sees the decoded body,
  not raw MIME source), which lists every URL it finds and opens your pick.
- **Mailbox shortcuts**: `\Cr` (`index`) tags every unread message in the
  current view and clears its New flag, in one step. `C`/`M` (`index`)
  add a mailbox-browser prompt (`?<toggle-mailboxes>`) on top of mutt's
  existing copy-message/save-message. `save-message` already IS mutt's
  "move" (copy, then mark the original deleted), not a separate command.
- **Performance**: `header_cache` caches every mailbox's parsed headers
  (GDBM, one file per mailbox under `~/.cache/mutt/headers/`) instead of
  re-parsing every message on each open, which matters once a Maildir
  reaches the tens of thousands of messages. No `message_cache_dir`: that only
  helps avoid IMAP re-fetches, and mutt never talks IMAP here. `tmpdir`
  (`~/.cache/mutt-tmp/`) keeps compose/attachment/pipe temp files out of
  plain `/tmp`, so a crash mid-compose doesn't leave stragglers you'd
  otherwise have to go hunting for. It's deliberately a *separate*
  top-level cache dir from `header_cache` above, so a cache cleaner can protect the
  header cache while still clearing this one every time (see `bin/sweep`'s
  `CACHE_KEEP`).
- **Colorscheme**: `mutt/colors/<family>_<variant>.muttrc`, one per
  theme family (see Theming under Components above), each role from that
  family's `palette.md` mapped to the nearest xterm 256-color index, since
  mutt has no truecolor support like kitty/vim. `<family>-theme` rewrites
  muttrc's `source` line on every switch, the same way it already
  rewrites kitty's `include`.
- **OAuth2 accounts** (Gmail, Outlook, etc.) authenticate through
  [ortie](https://github.com/pimalaya/ortie) rather than offlineimap's or
  msmtp's own OAuth2 machinery: `offlineimap/offlineimap.py`'s
  `get_ortie_token()` calls `ortie token show -a <account> -r` (the `-r`
  makes ortie refresh the cached token first if it's gone stale), and
  `oauth2_access_token_eval`/`passwordeval` both just shell out to it. No
  client-id/secret/refresh-token lives in these configs at all. Set up the
  account in ortie first (`ortie account configure`, then `ortie auth
  login`); offlineimap/msmtp never see that process.
- **Plain-password accounts** instead pull from [pass](https://www.passwordstore.org/)
  via `offlineimap.py`'s `get_pass()` / msmtp's `passwordeval`, e.g.
  `pass insert Mail/Example/you`, then reference that entry's path in the
  config. Nothing is ever written in cleartext in these files.
- **Gmail-specific gotcha**: Gmail's IMAP exposes labels as folders, so the
  same message can live under several "folders" simultaneously, and
  offlineimap has no cross-folder dedup. The example's `folderfilter`
  restricts Gmail to `All Mail` (+ `Trash`/`Spam`/`Drafts`, which don't
  overlap with it) to avoid double-storing every message on disk. Depending
  on your account's locale/branding, the real remote folder names may
  differ from the US-default `[Gmail]/...` used in the example (e.g. UK
  accounts use `[Google Mail]/...`, with `Bin` instead of `Trash`). A
  throwaway `folderfilter = lambda f: print(repr(f))` run once will tell
  you the real names before you lock in the filter.
- **Running it on demand**: `systemd/user/offlineimap-sync.{service,timer}`
  reruns the sync 15 minutes after the previous run *finishes*
  (`OnUnitActiveSec`, not a fixed clock time), so a long first-ever
  backfill doesn't immediately retrigger on top of itself, but it's
  deliberately NOT enabled for autostart, so it doesn't run continuously
  from every login/boot. `bin/mailsync start` turns it on for the current
  session only (first sync runs immediately, then every 15 min);
  `mailsync stop` stops both the timer and, if one happens to be mid-run,
  that sync too (safe to interrupt: offlineimap resumes cleanly next
  time). `mailsync status` reports which. If you'd rather it really did
  run continuously from boot, `systemctl --user enable --now
  offlineimap-sync.timer` once your real `offlineimap.conf` is in place.
  The service writes its (high-volume, one
  line per synced message) output to a timestamped log file under
  `~/.local/state/offlineimap/` via offlineimap's own `-l` flag, instead of
  the systemd journal. Create that directory before first enabling it.
  `bin/sweep` trims that file to the last day on every run (see its
  `OFFLINEIMAP_LOG_KEEP_DAYS` setting).

## ZSH Configuration

Modular setup with separate configuration files:
- `history.zsh`: command history settings
- `options.zsh`: shell behavior options
- `completion.zsh`: tab completion system
- `prompt.zsh`: command prompt
- `aliases.zsh`: ZSH-specific aliases
- `plugins.zsh`: plugin management

## Backup System

`bootstrap.sh link` never clobbers your data. Anything real that is in the way of
a symlink is first moved into a timestamped `~/.dotfiles-backup-<timestamp>/`
directory (preserving its relative path), then the symlink is created. Wrong-target
symlinks are simply replaced. To undo an install, run `./bootstrap.sh unlink` and,
if needed, move the originals back from that backup directory. Pass `--force` to
skip the backup and overwrite in place, or `--dry-run` to preview first.

## What's Not Included

For security reasons, the following are excluded:
- SSH keys and server configurations
- Real email account wiring (addresses, mail hosts, OAuth2/pass references) and GPG keys
- Password manager databases
- Personal scripts with sensitive information

Files like `ii/credentials`, `gitconfig`, `offlineimap/offlineimap.conf`, `msmtp/msmtprc`, `mutt/account.*`, and the server-related scripts ship with placeholder values, so fill in your own.

## Troubleshooting

**Missing file warnings**: Normal for public repositories. Run `./bootstrap.sh status` (a missing source shows as `NO-SRC`) or `./bootstrap.sh check` to audit the map.

**Undo installation**: Run `./bootstrap.sh unlink`, then restore any originals from `~/.dotfiles-backup-<timestamp>/`.

**Sway won't start**: Check dependencies and logs with `journalctl --user -u sway`

**Waybar fails to start / CSS parse error**: You likely haven't fixed the two `@import` placeholder paths in `swaywm/waybar/style.css` and `swaywm/wofi/style.css` yet. See Installation above.

**Waybar shows no icons**: Install `ttf-jetbrains-mono-nerd`. Waybar's icons are JetBrainsMono Nerd Font glyphs, not Font Awesome (an earlier version of this config used Font Awesome, but Arch's `woff2-font-awesome` package has corrupted glyphs for several codepoints this config uses, so it moved to a Nerd Font instead).

**Permission errors**: Run `chmod +x ./bootstrap.sh`

## Customization

Fork the repository and modify configurations to your needs. The modular structure allows easy customization of individual components without affecting the entire setup.

## License

MIT License. Use, modify, and distribute freely.

## Links

- [Litho colorscheme README](swaywm/litho/README.md): a stark, high-contrast grayscale scheme and how the dark/light switch works
- [Verdigris colorscheme README](swaywm/verdigris/README.md): an oxidized-copper full-color scheme and how the dark/light switch works
- [Sway Documentation](https://github.com/swaywm/sway/wiki)
- [Waybar Configuration](https://github.com/Alexays/Waybar/wiki)
- [Arch Linux Installation Guide](https://wiki.archlinux.org/title/Installation_guide)
- [One Config, One Watchdog: Rebuilding My ii IRC Setup Again](https://okubax.co.uk/2026/11/21/one-config-one-watchdog-rebuilding-my-ii-irc-setup-again/): the current ii IRC setup, including `networks.conf`, `ii-sway`, and the watchdog systemd unit
- [Keeping Offline Mail Sync Honest About OAuth Tokens](https://okubax.co.uk/2026/11/17/keeping-offline-mail-sync-honest-about-oauth-tokens/): current offlineimap + mutt + msmtp setup, and the OAuth2 token-refresh timer in `bin/oauth-token-refresh`
