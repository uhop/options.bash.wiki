# ansi-tput.sh

Alternative ANSI terminal control via `tput`. Use this when you need terminal-database-aware sequences or query terminal capabilities (dimensions, color count). For most use cases, [ansi.sh](./ansi.sh) is preferred.

**Bash requirement:** 4.3+
**Dependencies:** [ansi-utils.sh](./ansi‐utils.sh) (auto-loaded)
**Include guard:** `ansi::fg`
**Mutually exclusive with:** [ansi.sh](./ansi.sh) — source only one.

## Usage

```bash
source "/path/to/options.bash/ansi-tput.sh"

echo "${RED}Red text${RESET_ALL}"
ansi::out "Terminal: $(ansi::terminal::name)"
echo "Size: $(ansi::screen::cols)x$(ansi::screen::lines)"
```

## Simple command names

Like `ansi.sh`, this module defines uppercase globals on source:

**Colors:** `BLACK`, `RED`, `GREEN`, ..., `BRIGHT_BLACK`, `BRIGHT_RED`, ...
**Prefixed colors:** `FG_RED`, `BG_GREEN`, `FG_BRIGHT_CYAN`, ...
**Styles:** `BOLD`, `DIM`, `ITALIC`, `UNDERLINE`, `BLINK`, `REVERSE`, `HIDDEN`, `STRIKE`, `STANDOUT`, `RESET`, `RESET_ALL`, `RESET_BOLD`, ...
**Special:** `FG_BG_RESET` — reset both foreground and background colors.

Suppress with `ANSI_NO_SIMPLE_COMMAND_NAMES=1` before sourcing.

## Global data

### ansi_tput_colors

Associative array mapping color names to numbers (same as `ansi.sh`):

```
black=0, red=1, green=2, yellow=3, blue=4, magenta=5, cyan=6, white=7
```

### ansi_tput_text_styles

Indexed array of recognized text style names:

```
bold dim italic underline blink reverse hidden strike standout
reset_bold reset_dim reset_italic reset_underline reset_blink
reset_reverse reset_hidden reset_strike reset_standout reset
```

### ansi_tput_controls

Associative array mapping control names to `tput` capability names. Includes cursor operations, screen operations, clear operations, and text styles.

### ansi_tput_longname

Terminal long name (cached at source time).

## Core API (shared with ansi.sh)

These functions have the same signatures as their `ansi.sh` counterparts:

| Function | Description |
|---|---|
| `ansi::fg N` | Set foreground color |
| `ansi::bg N` | Set background color |
| `ansi::get NAME` | Look up escape sequence by name |
| `ansi::make STYLE...` | Compose styles (inherited from `ansi-utils.sh`) |
| `ansi::alias_simple_command_names [PREFIX]` | Define short global names |

### ansi::get NAME (tput variant)

Looks up in order:
1. `${NAME^^}` as a shell variable
2. `TEXT_${NAME^^}`
3. `FG_${NAME^^}`

## Additional functions

### ansi::tput::sgr BOOL...

Raw `tput sgr` call. Nine boolean arguments controlling:
standout, underline, reverse, blink, dim, bold, invis, protect, altcharset.

```bash
ansi::tput::sgr 0 0 0 0 0 1 0 0 0   # bold only
```

### Cursor functions

| Function | Description |
|---|---|
| `ansi::cursor::pos ROW COL` | Move cursor to position |
| `ansi::cursor::left N` | Move left N columns |
| `ansi::cursor::right N` | Move right N columns |
| `ansi::cursor::insert N` | Insert N blank characters |
| `ansi::cursor::insert_lines N` | Insert N blank lines |

### Terminal query functions

| Function | Description |
|---|---|
| `ansi::screen::lines` | Number of terminal rows |
| `ansi::screen::cols` | Number of terminal columns |
| `ansi::screen::colors` | Number of supported colors |
| `ansi::terminal::name` | Terminal long name |

```bash
echo "Terminal: $(ansi::terminal::name)"
echo "Size: $(ansi::screen::cols) x $(ansi::screen::lines)"
echo "Colors: $(ansi::screen::colors)"
```

## Internal functions

### ansi::tput::collect_codes ASSOC_ARRAY [PREFIX]

Batch-query `tput` for all entries in an associative array using `tput -S`. Used internally to populate globals efficiently at source time. Falls back to individual `tput` calls if batch mode fails.

### ansi::tput::define_colors [PREFIX]

Output shell assignments for all color variables.

### ansi::tput::define_controls [PREFIX]

Output shell assignments for all control/style variables.

### ansi::tput::alias_simple_color_names [PREFIX]

Output short color name assignments (e.g., `RED="${FG_RED}"`).

### ansi::tput::alias_simple_style_names [PREFIX]

Output short style name assignments (e.g., `BOLD="${TEXT_BOLD}"`).

## When to use ansi-tput.sh vs ansi.sh

| | ansi.sh | ansi-tput.sh |
|---|---|---|
| **Approach** | Raw escape sequences | Terminal database queries |
| **Bash version** | 4.0+ | 4.3+ |
| **True color** | `ansi::fg_true` / `ansi::bg_true` | Via `ansi::fg::true` / `ansi::bg::true` (from ansi-utils.sh) |
| **Terminal queries** | Not available | `ansi::screen::lines`, `::cols`, `::colors`, `ansi::terminal::name` |
| **Hyperlinks** | `ansi::hyperlink` | Not available |
| **Portability** | Works everywhere with VT100+ | Depends on terminfo database |
| **Performance** | Faster (no subprocess for tput) | Slower at source time (tput queries) |

Use `ansi.sh` unless you need terminal dimension queries or must respect the terminfo database.
