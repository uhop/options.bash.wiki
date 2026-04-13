# ansi-utils.sh

Shared ANSI utilities used by both [ansi.sh](./ansi.sh) and [ansi-tput.sh](./ansi‐tput.sh). Provides color math, escape-code stripping, style composition, and terminal-aware output helpers.

You typically do not need to source this module directly — it is loaded automatically by `ansi.sh` or `ansi-tput.sh`.

**Bash requirement:** 4.0+
**Include guard:** `ansi::out`

## Usage

```bash
# Usually loaded automatically via ansi.sh or ansi-tput.sh
source "/path/to/options.bash/ansi-utils.sh"
```

## Color math functions

### ansi::color::rgb R G B

Compute a 3-bit color code from RGB component flags. Each argument is treated as a boolean: 0 means off, non-zero means on.

```bash
ansi::color::rgb 1 0 0   # 1 (red)
ansi::color::rgb 1 1 0   # 3 (yellow)
ansi::color::rgb 1 1 1   # 7 (white)
```

### ansi::color::make_bright CODE

Add 8 to a color code to get its bright variant.

```bash
ansi::color::make_bright 1   # 9 (bright red)
```

### ansi::color::true R G B

Convert RGB values (0–255 each) to a 256-color palette code (16–231).

```bash
ansi::color::true 255 128 0   # maps to a 256-color code
```

### ansi::color::grey INTENSITY

Convert a greyscale intensity (0–255) to a 256-color greyscale code (232–255).

```bash
ansi::color::grey 128   # maps to a greyscale code
```

## Convenience color functions

These combine color math with `ansi::fg` / `ansi::bg` from the loaded ANSI module:

| Function | Description |
|---|---|
| `ansi::fg::rgb R G B` | Foreground from 3-bit RGB flags |
| `ansi::fg::bright_rgb R G B` | Bright foreground from 3-bit RGB flags |
| `ansi::fg::true R G B` | Foreground from 256-color RGB |
| `ansi::fg::grey INTENSITY` | Foreground greyscale |
| `ansi::bg::rgb R G B` | Background from 3-bit RGB flags |
| `ansi::bg::bright_rgb R G B` | Bright background from 3-bit RGB flags |
| `ansi::bg::true R G B` | Background from 256-color RGB |
| `ansi::bg::grey INTENSITY` | Background greyscale |

## Escape code utilities

### ansi::extract_sgr_commands CODE

Extract the numeric SGR parameters from an ANSI escape sequence. Handles various escape formats (`\e[`, `\033[`, `\x1B[`, raw ESC).

```bash
ansi::extract_sgr_commands $'\e[1;31m'
# Output: 1;31
```

Returns 1 and prints an error to stderr if the input is not a valid SGR sequence.

### ansi::make STYLE...

Compose multiple named styles, numeric codes, or raw escape sequences into a single combined sequence.

Each argument is resolved in order:
1. Named style → looked up via `ansi::get`.
2. Numeric string → wrapped as `\e[N;m`.
3. Otherwise → used as-is (assumed to be a raw escape sequence).

```bash
ansi::make bold italic cyan
# Output: combined escape sequence for bold + italic + cyan

ansi::make bold "$(ansi::fg_true 0 128 64)" "$(ansi::bg_true 255 255 128)"
# Output: combined true-color sequence
```

### ansi::strip STRING

Remove all ANSI escape codes from a string using `sed`.

```bash
ansi::strip "${RED}hello${RESET_ALL}"
# Output: hello
```

### ansi::length STRING

Return the visible length of a string after stripping ANSI codes.

```bash
ansi::length "${RED}hello${RESET_ALL}"
# Output: 5
```

## Output functions

### ansi::out ARGS...

Terminal-aware `echo -e`. Strips ANSI codes when stdout is not a terminal.

```bash
ansi::out "${BOLD}${GREEN}Done${RESET_ALL}"
# Terminal: bold green "Done"
# Piped: "Done"
```

Returns 0.

### ansi::warn ARGS...

Terminal-aware `echo -e` to stderr. Strips ANSI codes when stderr is not a terminal. **Returns 0** — safe to use under `set -e` when you need to print a warning without terminating.

```bash
ansi::warn "${YELLOW}Warning:${RESET_ALL} retrying in 5s"
```

### ansi::err ARGS...

Terminal-aware `echo -e` to stderr. Strips ANSI codes when stderr is not a terminal. **Always returns 1.**

```bash
ansi::err "${RED}Error${RESET_ALL}" || true
```

### ansi::prompt ARGS...

Like `ansi::out` but without a trailing newline (`echo -en`). Useful for interactive prompts.

```bash
ansi::prompt "${BOLD}Enter name: ${RESET_ALL}"
read -r name
```

Returns 0.
