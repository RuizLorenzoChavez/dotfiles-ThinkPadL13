# Dotfiles Reference: Keybindings & Aliases

A comprehensive reference for all custom keybindings, aliases, and shell functions configured across this repository. Most navigation bindings are tailored for the **Colemak** keyboard layout using **`h` / `n` / `e` / `i`** (Left / Down / Up / Right).

## Table of Contents

- [Hyprland](#hyprland)
- [WezTerm](#wezterm)
- [Neovim](#neovim)
- [Yazi](#yazi)
- [Zsh](#zsh)
- [Other Packages](#other-packages)

---

## Hyprland

Configured in [hyprland.lua](hypr/.config/hypr/hyprland.lua) with `us` (`colemak`) keyboard layout and **`SUPER`** as `mainMod`.

### Apps & System

| Keybinding | Action |
| :--- | :--- |
| `SUPER + Q` | Open terminal (`wezterm`) |
| `SUPER + C` | Close active window |
| `SUPER + M` | Exit Hyprland (`hyprshutdown` or `hyprctl dispatch exit`) |
| `SUPER + O` | Open file manager (`wezterm start -- yazi`) |
| `SUPER + SPACE` | Open app launcher (`~/.config/rofi/launchers/type-1/launcher.sh`) |
| `Print` | Open [rofi-screenshot.sh](hypr/.config/hypr/scripts/rofi-screenshot.sh) (Region Copy/Annotate, Active Window, Fullscreen) |
| `SUPER + V` | Open [rofi-clipboard.sh](hypr/.config/hypr/scripts/rofi-clipboard.sh) (pick from `cliphist` and copy) |
| `SUPER + SHIFT + V` | Delete selected entry from `cliphist` |

### Layout & Window States

| Keybinding | Action |
| :--- | :--- |
| `SUPER + T` | Toggle floating |
| `SUPER + F` | Toggle fullscreen |
| `SUPER + P` | Toggle pseudotiling |
| `SUPER + J` | Toggle split (dwindle layout) |
| `SUPER + Y` | Pin window (visible on all workspaces) |

### Focus, Movement & Resizing

| Keybinding | Action |
| :--- | :--- |
| `SUPER + h / n / e / i` | Move focus Left / Down / Up / Right |
| `SUPER + Left / Down / Up / Right` | Move focus Left / Down / Up / Right (arrow fallback) |
| `SUPER + SHIFT + h / n / e / i` | Move/swap active window Left / Down / Up / Right |
| `SUPER + CTRL + h / n / e / i` | Resize active window by 40px (Left / Down / Up / Right, repeating) |
| `SUPER + LMB (drag)` | Move window |
| `SUPER + RMB (drag)` | Resize window |

### Workspaces & Monitors

| Keybinding / Gesture | Action |
| :--- | :--- |
| `SUPER + 1..9, 0` | Switch to workspace `1..10` |
| `SUPER + SHIFT + 1..9, 0` | Move active window to workspace `1..10` |
| `SUPER + ,` / `SUPER + .` | Switch to previous / next existing workspace (`e-1` / `e+1`) |
| `SUPER + SHIFT + ,` / `SUPER + SHIFT + .` | Move active window to previous / next monitor (`-1` / `+1`) |
| `SUPER + S` | Toggle special workspace (`magic` scratchpad) |
| `SUPER + SHIFT + S` | Move active window to special workspace (`magic`) |
| `SUPER + Scroll Down / Up` | Switch to next / previous existing workspace |
| 3-finger horizontal swipe | Switch workspace |

### Multimedia & Brightness

| Key | Action |
| :--- | :--- |
| `XF86AudioRaiseVolume` | Increase volume by 5% (max 100%, `wpctl`) |
| `XF86AudioLowerVolume` | Decrease volume by 5% (`wpctl`) |
| `XF86AudioMute` | Toggle audio mute (`wpctl`) |
| `XF86AudioMicMute` | Toggle microphone mute (`wpctl`) |
| `XF86MonBrightnessUp` / `Down` | Increase / decrease screen brightness by 5% (`brightnessctl`) |
| `XF86AudioPlay` / `Pause` | Play / pause media (`playerctl`) |
| `XF86AudioNext` / `Prev` | Next / previous media track (`playerctl`) |

---

## WezTerm

Configured in [wezterm.lua](wezterm/.config/wezterm/wezterm.lua). The **Leader** key is **`Ctrl + a`** (1000ms timeout).

| Keybinding | Action |
| :--- | :--- |
| `Leader + r` | Split pane horizontally (right, preserves CWD) |
| `Leader + d` | Split pane vertically (down, preserves CWD) |
| `Leader + h / n / e / i` | Focus pane Left / Down / Up / Right |
| `Leader + s` | Enter `resize_pane` mode (`h/n/e/i` to resize by 2 cells; `Esc` or `Enter` to exit) |
| `Leader + z` | Toggle pane zoom/maximize |
| `Leader + x` | Close current pane (with confirmation) |
| `Leader + c` | Spawn new tab (preserves CWD) |
| `Leader + p` / `Leader + f` | Previous / next tab |
| `Leader + w` | Fuzzy workspace launcher |
| `Leader + [` | Activate Copy Mode |
| `Leader + Shift + R` | Reload WezTerm configuration |

---

## Neovim

Configured in [init.lua](nvim/.config/nvim/init.lua), [keymaps.lua](nvim/.config/nvim/lua/config/keymaps.lua), and `nvim/.config/nvim/lua/plugins/*.lua`. **`Space`** is both `mapleader` and `maplocalleader`.

### Core Navigation & Editing

Modes: `n` = Normal, `x` = Visual, `o` = Operator-pending, `i` = Insert.

| Mode | Keybinding | Action |
| :--- | :--- | :--- |
| `n, x, o` | `h` / `n` / `e` / `i` | Left / Down / Up / Right |
| `n, x, o` | `H` / `I` | Start of line (`^`) / End of line (`$`) |
| `n, x, o` | `N` / `E` | Jump 5 lines down (`5j`) / 5 lines up (`5k`) |
| `n, x, o` | `j` / `l` | Start of previous word (`b`) / start of next word (`w`) |
| `n, x, o` | `J` / `L` | End of word (`e`) / end of WORD (`E`) |
| `n, x, o` | `gj` / `gJ` | End of previous word (`ge`) / end of previous WORD (`gE`) |
| `n, x, o` | `k` / `K` | Insert (`i`) / Insert at start of line (`I`) |
| `n, x, o` | `m` / `M` | Next search result (`n`) / Previous search result (`N`) |
| `n` | `<leader>m` | Set mark (`m`) |
| `n` | `<leader>j` | Join lines (`J`) |
| `n` | `<C-h>` / `<C-n>` / `<C-e>` / `<C-i>` | Focus Left / Lower / Upper / Right window |
| `n` | `<C-d>` / `<C-u>` | Half-page down / up (centered with `zz`) |
| `n` | `<Esc>` | Clear search highlights (`:nohlsearch`) |
| `x` | `<` / `>` | Unindent / indent while keeping visual selection |
| `x` | `p` | Paste over selection without overwriting clipboard |
| `i, x` | `tn` | Quick exit to Normal mode (`<Esc>`) |
| `n` | `]b` / `[b` | Next / previous buffer |
| `n` | `<leader>bd` | Close current buffer (`:bdelete`) |

### Plugin Keybindings

#### Dashboard ([snacks.nvim](nvim/.config/nvim/lua/plugins/snacks.lua))

| Key | Action |
| :--- | :--- |
| `f` | Find File (`:FzfLua files`) |
| `n` | New File |
| `g` | Find Text (`:FzfLua live_grep`) |
| `r` | Recent Files (CWD only) |
| `c` | Open Neovim Config |
| `s` | Restore Session |
| `l` | Open Lazy |
| `q` | Quit |

#### Finder, File Managers & Git

| Plugin | Keybinding | Action |
| :--- | :--- | :--- |
| [fzf-lua](nvim/.config/nvim/lua/plugins/fzf.lua) | `<leader>ff` | Find files |
| | `<leader>fg` | Live grep (search text) |
| | `<leader>fb` | Find open buffers |
| | `<leader>fh` | Search Neovim help tags |
| [neo-tree.nvim](nvim/.config/nvim/lua/plugins/neo-tree.lua) | `<leader>e` | Toggle Neo-tree sidebar (right) |
| | `h` / `i` (in Neo-tree) | Close node / Open (`n`/`e` unmapped for navigation) |
| [yazi.nvim](nvim/.config/nvim/lua/plugins/yazi.lua) | `<leader>y` (`n, v`) | Open Yazi at current file |
| | `<leader>Y` | Open Yazi in project root |
| | `<F1>` | Show Yazi help |
| [lazygit.nvim](nvim/.config/nvim/lua/plugins/lazygit.lua) | `<leader>gg` | Open LazyGit |

#### LSP, Formatting & Completion

| Plugin | Keybinding | Action |
| :--- | :--- | :--- |
| [conform.nvim](nvim/.config/nvim/lua/plugins/conform.lua) | `<leader>cf` | Format buffer (also formats on save) |
| [lsp.lua](nvim/.config/nvim/lua/plugins/lsp.lua) | `<leader>k` | Hover documentation |
| | `gd` | Go to definition |
| | `gr` | Go to references |
| | `<leader>rn` | Rename symbol |
| | `<leader>ca` | Code action |
| | `<leader>d` | Show line diagnostic float |
| [blink.cmp](nvim/.config/nvim/lua/plugins/blink.lua) | *default preset* | Standard `blink.cmp` completion keymap |

#### Notebooks & Databases

| Plugin | Keybinding | Action |
| :--- | :--- | :--- |
| [molten-nvim](nvim/.config/nvim/lua/plugins/molten.lua) | `<leader>mi` | Init kernel |
| | `<leader>ml` | Run current line |
| | `<leader>mv` (`v`) | Run visual selection |
| | `<leader>mc` | Re-run cell |
| | `<leader>mo` / `<leader>mh` | Show / hide output |
| | `<leader>md` | Delete cell output |
| [vim-dadbod-ui](nvim/.config/nvim/lua/plugins/dadbod.lua) | `<leader>db` | Toggle Database UI |

---

## Yazi

Configured in [keymap.toml](yazi/.config/yazi/keymap.toml) with Colemak **`h` / `n` / `e` / `i`** navigation across all contexts (`[mgr]`, `[tasks]`, `[spot]`, `[pick]`, `[input]`, `[confirm]`, `[cmp]`, `[help]`).

### Manager (`[mgr]`) Navigation & Selection

| Keybinding | Action |
| :--- | :--- |
| `h` / `i` (or `Left` / `Right`) | Leave to parent directory / enter child directory |
| `n` / `e` (or `Up` / `Down`) | Previous / next file |
| `H` / `I` | Back to previous / forward to next directory in history |
| `gg` / `G` (or `Home` / `End`) | Jump to top / bottom |
| `<C-u>` / `<C-d>` | Scroll up / down half page |
| `<C-b>` / `<C-f>` | Scroll up / down full page |
| `E` / `N` | Seek up / down 5 units in preview |
| `<Space>` | Toggle selection and move down |
| `<C-a>` / `<C-r>` | Select all / invert selection |
| `v` / `V` | Visual mode (select / unset) |
| `<Tab>` | Spot hovered file |
| `q` / `Q` / `<C-c>` | Quit / quit without cwd-file / close tab |
| `~` or `<F1>` | Open help |

### Manager Operations, Search & Copy

| Keybinding | Action |
| :--- | :--- |
| `o` / `<Enter>` | Open selected files (`O` / `<S-Enter>` for interactive) |
| `y` / `x` / `Y` / `X` | Yank (copy) / yank (cut) / unyank |
| `p` / `P` | Paste / paste (force overwrite) |
| `-` / `_` / `<C-->` | Symlink absolute / symlink relative / hardlink |
| `d` / `D` | Trash / permanently delete |
| `a` / `A` / `r` | Create file (trailing `/` for dir) / bulk create / rename |
| `;` / `:` | Run shell command (interactive / blocking) |
| `.` | Toggle hidden files |
| `s` / `S` / `<C-s>` | Search via `fd` / search content via `rg` / cancel search |
| `z` / `Z` | Jump via `fzf` / jump via `zoxide` |
| `f` | Smart filter |
| `/` / `?` / `k` / `K` | Find next / find previous / next found / previous found |
| `cc` / `cC` / `cd` / `cD` / `cf` / `cn` | Copy path / URL / dirpath / dirURL / filename / name without ext |

### Linemode, Sorting, Goto & Tabs

| Keybinding | Action |
| :--- | :--- |
| `ms` / `mp` / `mb` / `mm` / `mo` / `mn` | Linemode: size / permissions / btime / mtime / owner / none |
| `,m` / `,b` / `,e` / `,a` / `,n` / `,s` / `,r` | Sort by mtime / btime / ext / alphabetical / natural / size / random (uppercase reverses) |
| `gh` / `gc` / `gd` / `gt` | Go to `~` / `~/.config` / `~/Downloads` / trash bin |
| `g<Space>` / `gf` | Jump interactively / follow symlink |
| `tt` / `tr` | Create tab in CWD / rename current tab |
| `1..9` / `[` / `]` / `{` / `}` | Switch to tab 1–9 / prev / next / swap prev / swap next |
| `w` | Show task manager |

### Modal Contexts (`[tasks]`, `[spot]`, `[pick]`, `[confirm]`, `[cmp]`, `[input]`, `[help]`)

- **Navigation (`n`/`e`, `h`/`i`)**: `n`/`e` move up/down in `[tasks]`, `[spot]`, `[pick]`, `[confirm]`, `[help]`, and history in `[input]`; `h`/`i` swipe files in `[spot]` and move character-wise in `[input]`; `<A-n>`/`<A-e>` navigate `[cmp]`.
- **`[input]` Vi-mode Colemak adjustments**:
  - `k` / `K`: Insert mode / move to BOL and insert (replaces `i`/`I`).
  - `j` / `J`: End of word / WORD (replaces `e`/`E`).
  - `a` / `A` / `v` / `r`: Append / append at EOL / visual / replace.
  - `u` / `U` / `<C-r>`: Undo (or lowercase in visual) / uppercase / redo.
- **`[confirm]`**: `y` submits, `l` cancels.

---

## Zsh

Configured in [bindings.zsh](zsh/.config/zsh/bindings.zsh), [aliases.zsh](zsh/.config/zsh/aliases.zsh), [fzf.zsh](zsh/.config/zsh/fzf.zsh), and [.zshrc](zsh/.config/zsh/.zshrc).

### Keybindings

| Keybinding | Mode | Action |
| :--- | :--- | :--- |
| `Esc` | Vi mode | Enter Normal (`vicmd`) mode (`KEYTIMEOUT=1`) |
| `h` / `n` / `e` / `i` | `vicmd`, `visual` | Left / Down (history) / Up (history) / Right |
| `u` / `U` | `vicmd` | Insert (`vi-insert`) / Insert at start of line (`vi-insert-bol`) |
| `l` | `vicmd` | Undo (`vi-undo-change`) |
| `f` | `vicmd` | Forward to end of word (`vi-forward-word-end`) |
| `Ctrl + Space` | `viins` | Accept `zsh-autosuggestions` |
| `Alt + f` | `viins` | Forward word |
| `Ctrl + R` | `viins`, `vicmd` | `fzf` history search (`fzf-history-widget`) |
| `Ctrl + T` | `viins` | `fzf` file picker (`fd` + `bat` preview) |
| `Ctrl + L` | `viins`, `vicmd` | Clear screen |
| `Alt + r` | `viins`, `vicmd` | Reload shell (`exec zsh`) |

### Aliases & Functions

#### Files, Navigation & Core

| Alias / Function | Command / Behavior |
| :--- | :--- |
| `y` | Launch `yazi` and `cd` into its last directory on exit |
| `ll` | `eza --hyperlink -l -h --icons --group-directories-first -b -F --git --sort=age` |
| `lu` | `ll -a` |
| `ly` | `eza --tree --icons --group-directories-first --sort=age` |
| `cat` | `bat` (or `batcat`) |
| `cls` | `clear` |
| `grep` | `rg --color=auto` |
| `diff` | `diff --color=auto` |
| `df` | `df -h` |
| `vi` | `nvim` |
| `extract <file>` / `x <file>` | Extract `.tar.*`, `.bz2`, `.gz`, `.zip`, `.7z`, `.rar`, `.xz`, `.zst` |
| `web-search <query>` | Search DuckDuckGo Lite in `w3m` |

#### Git & Package Management

| Alias | Command |
| :--- | :--- |
| `g` | `git` |
| `ga` | `git add` |
| `gcm` | `git commit -m` |
| `gp` | `git push origin` |
| `gcr` | `git clone` |
| `install` | `sudo pacman -S --needed` |
| `uninstall` | `sudo pacman -R` |
| `update` | `sudo pacman -Syu` |
| `installed` | `sudo pacman -Q` |
| `yay-install` | `yay -S` |
| `fullbat` | `sudo tlp fullcharge` |

#### NetworkManager (`nmcli`)

| Alias | Command |
| :--- | :--- |
| `wifi-scan` | `nmcli device wifi list` |
| `wifi-list` | `nmcli -f NAME,TYPE,DEVICE connection show \| grep wifi` |
| `wifi-add` | `nmcli --ask device wifi connect` |
| `wifi-connect` | `nmcli connection up` |
| `wifi-disconnect` | `nmcli connection down` |
| `plane-on` / `plane-off` | `nmcli radio all on` / `off` |

#### Bluetooth (`bluetoothctl`)

| Alias / Function | Command / Behavior |
| :--- | :--- |
| `bton` / `btoff` | `bluetoothctl power on` / `off` |
| `btscan` | `bluetoothctl --timeout 10 scan on` |
| `btpaired` | `bluetoothctl devices Paired` |
| `btconn-list` | `bluetoothctl devices Connected` |
| `btconn <MAC>` / `btdisc <MAC>` | Connect / disconnect a device |
| `btforget <MAC>` | Remove (unpair) a saved device |
| `btsetup <MAC>` | Automated no-input pair, trust, and connect |
| `btpair-kb <MAC>` | Interactive `KeyboardDisplay` pairing helper |

---

## Other Packages

- **Rofi** ([config.rasi](rofi/.config/rofi/config.rasi)): Uses default Rofi keybindings; invoked via Hyprland (`SUPER + SPACE`, `SUPER + V`, `Print`).
- **Waybar** ([config.jsonc](waybar/.config/waybar/config.jsonc)): Display-only modules (click/scroll actions on `mpris`, `pulseaudio`, and `backlight` are intentionally disabled).
- **VS Code / Code - OSS** ([settings.json](code/.config/Code%20-%20OSS/User/settings.json)): Editor, theme, and Python/Ruff settings only; no custom keybindings defined.
