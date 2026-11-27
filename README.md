# rofi-finders

Fuzzy finders in rofi for things an app launcher doesn't index:

| key | finds | Enter | copy key | alt key |
|---|---|---|---|---|
| `ghr` | your GitHub repos | open in browser | copy URL | terminal in the clone (clones it first if missing) |
| `ghi` | issues involving you | open | copy URL | |
| `ghp` | pull requests involving you | open | copy URL | |
| `fh` | Firefox history, with the container of the last visit | open in that container | copy URL | |
| `fbm` | Firefox bookmarks | open | copy URL | |
| `ch` | Chrome history across profiles | open in that profile | copy URL | |
| `fp` | git checkouts under your project roots | terminal there | copy path | editor there |
| `fkill` | your processes, by CPU | SIGTERM | | SIGKILL |
| `fport` | listening TCP ports | kill the owner | | |

Plus any shell command you add to the config, run in a terminal (the example config
has file, ripgrep and docker finders built on fzf).

The copy key is Ctrl+y and the alt key is Ctrl+o by default; each list shows its keys
under the input.

GitHub and browser lists open from a cache in `~/.cache/rofi-finders` and refresh in
the background when stale, so opening stays instant and the next open is current.
Run `rofi-finders --warm` at login to fill every cache.

## Requirements

- Python 3.11 or newer (for `tomllib`), rofi (tested with 2.1.1)
- per finder: `gh` (logged in) for the GitHub ones, `fd` for projects, `ss` for ports
- `wl-copy` and `notify-send` by default; both are configurable
- a Nerd Font for the icons (or set them to `""`)

Finders whose tools or browser profile are missing are left out of the menu.

## Install

```sh
git clone <this repo> ~/src/rofi-finders
ln -s ~/src/rofi-finders/rofi-finders ~/.local/bin/
ln -s ~/src/rofi-finders/theme/finders.rasi ~/.config/rofi/
mkdir -p ~/.config/rofi-finders
cp ~/src/rofi-finders/config.example.toml ~/.config/rofi-finders/config.toml
```

Bind a key in your compositor, for example:

```
# mango / hyprland-style
bind=SUPER,o,spawn_shell,pkill -x rofi || rofi-finders
# sway
bindsym $mod+o exec pkill -x rofi || rofi-finders
```

## Usage

```
rofi-finders              menu of all finders
rofi-finders fh github    one finder, pre-filtered
rofi-finders --list       enabled finders
rofi-finders --warm       refresh every cache
```

## Configuration

`~/.config/rofi-finders/config.toml` (or `$ROFI_FINDERS_CONFIG`). Every key is
optional; [config.example.toml](config.example.toml) lists them with their defaults:
terminal, editor, clipboard, project roots, clone directory, browser profile
locations, keys, colors, icons, which finders appear and in what order, and custom
finders.

A custom finder:

```toml
[[custom]]
key = "fpkg"
label = "Installed package"
command = 'pacman -Qq | fzf --query "$FINDER_QUERY" --preview "pacman -Qil {}"'
```

Firefox containers: history entries open in the container of their last visit
through `ext+container:` links, which need the "Open external links in a container"
add-on. Entries without a container open as normal tabs.
