# ansi.sh

ANSI terminal control via raw escape sequences. This is the **primary** ANSI module — use it unless you specifically need `tput`-based terminal queries.

**Bash requirement:** 4.0+
**Dependencies:** [ansi-utils.sh](./ansi‐utils.sh) (auto-loaded)
**Include guard:** `ansi::fg`
**Mutually exclusive with:** [ansi-tput.sh](./ansi‐tput.sh) — source only one.

## Usage

```bash
source "/path/to/options.bash/ansi.sh"

ansi::out "${RED}Error:${RESET_ALL} something went wrong"
ansi::out "${BOLD}${GREEN}Success${RESET_ALL}"
```

## Simple command names

On source, this module defines uppercase global variables for direct use:

**Colors** (foreground shortcuts):
`BLACK`, `RED`, `GREEN`, `YELLOW`, `BLUE`, `MAGENTA`, `CYAN`, `WHITE`,
`BRIGHT_BLACK`, `BRIGHT_RED`, `BRIGHT_GREEN`, `BRIGHT_YELLOW`, `BRIGHT_BLUE`, `BRIGHT_MAGENTA`, `BRIGHT_CYAN`, `BRIGHT_WHITE`

**Prefixed colors:**
`FG_RED`, `FG_GREEN`, ..., `FG_BRIGHT_RED`, ..., `BG_RED`, `BG_GREEN`, ..., `BG_BRIGHT_RED`, ...

**Styles:**
`BOLD`, `DIM`, `ITALIC`, `UNDERLINE`, `BLINK`, `REVERSE`, `HIDDEN`, `STRIKE_THROUGH`, `RESET_ALL`,
`RESET_BOLD`, `RESET_DIM`, `RESET_ITALIC`, `RESET_UNDERLINE`, etc.

**Prefixed styles:**
`TEXT_BOLD`, `TEXT_DIM`, `TEXT_ITALIC`, `TEXT_UNDERLINE`, `TEXT_RESET_ALL`, etc.

**Suppress:** Set `ANSI_NO_SIMPLE_COMMAND_NAMES=1` before sourcing to skip these definitions, then optionally call `eval "$(ansi::alias_simple_command_names)"` later or with a prefix.

## Global data

### ansi_style_colors

Associative array mapping color names to numeric codes:

```
black=0, red=1, green=2, yellow=3, blue=4, magenta=5, cyan=6, white=7
```

### ansi_style_sgr_commands

Associative array of all named escape sequences. Keys include:

- **Text styles:** `text_bold`, `text_dim`, `text_italic`, `text_underline`, `text_blink`, `text_reverse`, `text_hidden`, `text_strike_through`, `text_reset_all`, `text_overline`, `text_curly_underline`, `text_double_underline`, etc.
- **Default colors:** `fg_default`, `bg_default`
- **Named colors:** `fg_red`, `fg_bright_red`, `bg_green`, `bg_bright_green`, etc.
- **Cursor movement:** `cursor_up1`, `cursor_down1`, `cursor_left1`, `cursor_right1`, `cursor_next_line1`, `cursor_prev_line1`, `cursor_column1`, `cursor_home`, `cursor_forward1`, `cursor_backward1`
- **Cursor management:** `cursor_save`, `cursor_restore`, `cursor_save_pos`, `cursor_restore_pos`, `cursor_get_pos`, `cursor_show`, `cursor_hide`
- **Clear:** `clear_eos`, `clear_bos`, `clear_screen`, `clear_screen_all`, `clear_eol`, `clear_bol`, `clear_line`
- **Screen:** `screen_scroll_up1`, `screen_scroll_down1`, `screen_save`, `screen_restore`, `screen_alt_on`, `screen_alt_off`, `screen_report_focus_on`, `screen_report_focus_off`
- **Miscellaneous:** `wrapping_on`, `wrapping_off`, `bracketed_paste_on`, `bracketed_paste_off`, `esc`, `cursor_delete`, `cursor_go_up1`

## Functions

### ansi::fg N

Return a foreground color escape sequence by number:
- 0–7: standard colors
- 8–15: bright colors
- 16–255: extended 256-color palette

```bash
echo -e "$(ansi::fg 1)Red text$(ansi::get reset_all)"
```

### ansi::bg N

Return a background color escape sequence by number (same ranges as `ansi::fg`).

### ansi::fg_true R G B

Return a 24-bit true color foreground sequence.

```bash
echo -e "$(ansi::fg_true 0 128 255)Custom blue$(ansi::get reset_all)"
```

### ansi::bg_true R G B

Return a 24-bit true color background sequence.

### ansi::decoration N

Return a decoration (underline) color sequence using the 256-color palette.

### ansi::decoration_true R G B

Return a 24-bit true color decoration sequence.

### ansi::get NAME

Look up an escape sequence by name. Tries three lookups in order:
1. Exact match in `ansi_style_sgr_commands[NAME]`
2. `ansi_style_sgr_commands[text_NAME]`
3. `ansi_style_sgr_commands[fg_NAME]`

```bash
ansi::get "bold"        # returns \e[1m
ansi::get "red"         # returns \e[31m (via fg_red)
ansi::get "reset_all"   # returns \e[0m (via text_reset_all)
```

### ansi::sgr::make STYLE...

Compose multiple styles into a **single SGR escape sequence** by extracting and merging the numeric parameters.

```bash
ansi::sgr::make bold italic red
# Output: \e[1;3;31m
```

Accepts named styles (via `ansi::get`), numeric codes, or raw escape sequences.

### ansi::sgr::define_commands [PREFIX]

Output shell assignment statements for all named SGR commands. Used internally at source time.

### ansi::alias_simple_command_names [PREFIX]

Output shell assignment statements for short color and style names. Called automatically unless `ANSI_NO_SIMPLE_COMMAND_NAMES=1`.

### Cursor movement

| Function | Description |
|---|---|
| `ansi::cursor::pos ROW COL` | Move cursor to position |
| `ansi::cursor::up [N]` | Move up N lines (default 1) |
| `ansi::cursor::down [N]` | Move down N lines |
| `ansi::cursor::left [N]` | Move left N columns |
| `ansi::cursor::right [N]` | Move right N columns |
| `ansi::cursor::forward [N]` | Move forward N columns |
| `ansi::cursor::backward [N]` | Move backward N columns |
| `ansi::cursor::next_line [N]` | Move to beginning of Nth next line |
| `ansi::cursor::prev_line [N]` | Move to beginning of Nth previous line |
| `ansi::cursor::column [N]` | Move to column N |
| `ansi::cursor::pos_alt ROW COL` | Move cursor (HVP variant) |

### Screen scrolling

| Function | Description |
|---|---|
| `ansi::screen::scroll_up [N]` | Scroll up N lines (default 1) |
| `ansi::screen::scroll_down [N]` | Scroll down N lines |

### Hyperlinks

### ansi::hyperlink URL [TEXT]

Create an [OSC 8 hyperlink](https://github.com/Alhadis/OSC8-Adoption). If `TEXT` is omitted, the URL itself is used as the display text.

```bash
ansi::out "Visit $(ansi::hyperlink "https://example.com" "Example")"
```

## Examples

### Basic colored output

```bash
source ansi.sh

ansi::out "${RED}Error:${RESET_ALL} file not found"
ansi::out "${BOLD}${GREEN}✓${RESET_ALL} All tests passed"
ansi::out "${DIM}(${ITALIC}skipping...${RESET_ITALIC})${RESET_DIM}"
```

### Composing styles

```bash
# Method 1: concatenate globals
echo -e "${BOLD}${UNDERLINE}${CYAN}Title${RESET_ALL}"

# Method 2: ansi::make (returns combined sequence)
header="$(ansi::make bold underline cyan)"
echo -e "${header}Title$(ansi::get reset_all)"

# Method 3: ansi::sgr::make (single SGR sequence)
echo -e "$(ansi::sgr::make bold underline cyan)Title$(ansi::get reset_all)"
```

### True color

```bash
echo -e "$(ansi::fg_true 255 165 0)Orange text$(ansi::get reset_all)"
echo -e "$(ansi::bg_true 30 30 30) Dark background $(ansi::get reset_all)"
```
