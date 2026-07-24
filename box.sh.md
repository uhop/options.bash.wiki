# box.sh

Text box layout engine for multi-line strings. Normalize line widths, add padding, align within a bounding box, frame with border themes, and stack boxes horizontally or vertically.

**Bash requirement:** 4.0+
**Dependencies:** [string.sh](./string.sh) (auto-loaded)
**Include guard:** `box::make`

## Usage

```bash
source "/path/to/options.bash/box.sh"

lines=$(box::make "Hello" "World" "!")
box=$(box::exec "$lines" pad_lr 2 2 pad_tb 1 1)
box::out "$box"
```

## Concepts

A "box" is a multi-line string where each line has the same visible width. `box::exec` processes a multi-line string through a pipeline of layout commands, producing a normalized box.

Lines are separated by newlines (`\n`). The pipeline commands operate on an internal array of lines and output the result as a multi-line string.

## Functions

### box::make_lines LINE...

Join arguments into a multi-line string. Each argument becomes one line. Embedded `\n` sequences are expanded.

```bash
lines=$(box::make_lines "Hello" "World")
# Equivalent to: lines=$'Hello\nWorld'
```

### box::make LINE...

Shortcut for `box::make_lines` + `normalize left`. Creates a box with all lines padded to equal width (left-aligned).

```bash
box=$(box::make "Hi" "World" "!")
# Result:
# Hi   
# World
# !    
```

### box::get_width STRING

Return the visible width of the first line (after stripping ANSI codes).

```bash
box::get_width "$box"   # e.g., 5
```

### box::get_height STRING

Return the number of lines.

```bash
box::get_height "$box"   # e.g., 3
```

### box::exec STRING CMD...

Process a multi-line string through a pipeline of commands. Commands are processed left-to-right, each consuming its own arguments from the argument list.

```bash
box::exec "$lines" normalize left pad_lr 2 2 pad_tb 1 1
box::exec "$lines" set_pad '.' n c ph 2 2 pv 1 1
box::exec "$lines" align_lr center 40 align_tb center 10
```

#### Pipeline commands

| Command | Alias | Arguments | Description |
|---|---|---|---|
| `normalize` | `n` | ALIGN | Pad all lines to equal width using the given alignment |
| `pad_lr` | `ph` | LEFT RIGHT | Add LEFT padding characters to the left, RIGHT to the right |
| `pad_tb` | `pv` | TOP BOTTOM | Add TOP blank lines above, BOTTOM below |
| `align_lr` | `ah` | ALIGN WIDTH | Align the box within a horizontal space of WIDTH |
| `align_tb` | `av` | ALIGN HEIGHT | Align the box within a vertical space of HEIGHT |
| `frame` | `f` | THEME | Draw a border around the box using theme THEME |
| `set_pad` | `sp` | CHAR | Change the padding character (default: space) |
| `clean` | `c` | _(none)_ | Strip ANSI codes from all lines |
| `extract` | `e` | FROM COUNT | Extract COUNT lines starting at index FROM |

**Alignment values:**

- Horizontal: `left` / `l`, `right` / `r`, `center` / `c`
- Vertical: `top` / `t`, `bottom` / `b`, `center` / `c`

**Frame themes:** `ascii`, `unicode`, `rounded`, `double`, `heavy` — plus custom themes (see [frame](#frame-theme)).

#### normalize

Pad all lines to the width of the longest line.

```bash
box::exec "$lines" normalize left    # pad right
box::exec "$lines" n r               # pad left
box::exec "$lines" n center          # pad both sides
```

#### pad_lr LEFT RIGHT

Add padding characters to each line.

```bash
box::exec "$box" pad_lr 2 2          # 2 spaces each side
box::exec "$box" set_pad '.' ph 3 3  # 3 dots each side
```

#### pad_tb TOP BOTTOM

Add blank lines (filled with the current pad character to match line width).

```bash
box::exec "$box" pad_tb 1 1          # 1 blank line above and below
```

#### align_lr ALIGN WIDTH

Align the box within a wider horizontal space. Each line is padded to WIDTH.

```bash
box::exec "$box" align_lr center 40  # center in 40-char width
```

#### align_tb ALIGN HEIGHT

Align the box within a taller vertical space. Blank lines are added to reach HEIGHT.

```bash
box::exec "$box" align_tb center 10  # center in 10 lines
```

#### frame THEME

Draw a border around the box. Width and height grow by 2. `THEME` is one of `ascii` (`+-|`), `unicode` (`┌┐└┘─│`), `rounded` (`╭╮╰╯─│`), `double` (`╔╗╚╝═║`), `heavy` (`┏┓┗┛━┃`), or a custom theme.

```bash
box::exec "$box" frame rounded
box::exec "$lines" normalize center pad_lr 2 2 frame rounded   # inner padding
box::exec "$lines" normalize center frame rounded pad_lr 2 2   # outer margin
```

Padding before `frame` is inner padding; padding after is outer margin — the distinction is just command order.

A theme is a global `box_theme_<name>` holding exactly 6 characters: the top-left, top-right, bottom-left, and bottom-right corners, then the horizontal and vertical edge characters. Define your own to add a theme:

```bash
box_theme_stars='******'
box::exec "$box" frame stars
```

#### set_pad CHAR

Change the character used by subsequent padding/alignment operations.

```bash
box::exec "$lines" set_pad '*' normalize center set_pad '.' pad_lr 2 2
```

#### clean

Strip ANSI escape codes from all lines (via `string::clean`).

#### extract FROM COUNT

Extract a sub-range of lines (0-indexed).

```bash
box::exec "$box" extract 1 3         # lines 1, 2, 3
```

### box::stack_lr STRING1 STRING2

Stack two boxes side-by-side. Both boxes **must have the same height** (number of lines).

```bash
left=$(box::exec "$lines1" normalize left pad_lr 1 1 pad_tb 0 1)
right=$(box::exec "$lines2" normalize left align_tb top 3)
result=$(box::stack_lr "$left" "$right")
box::out "$result"
```

### box::stack_tb STRING1 STRING2

Stack two boxes vertically. Both boxes **must have the same width** (line length).

```bash
top=$(box::exec "$lines1" normalize left pad_lr 2 2)
bottom=$(box::exec "$lines2" normalize left align_lr left 10)
result=$(box::stack_tb "$top" "$bottom")
box::out "$result"
```

### box::out STRING

Terminal-aware multi-line output. Each line is printed with `echo -e`. When stdout is not a terminal, ANSI codes are stripped.

Returns 0.

### box::warn STRING

Like `box::out` but to stderr. **Returns 0** — safe to use under `set -e`.

### box::err STRING

Like `box::out` but to stderr. **Returns 1.**

## Examples

### Padded centered box

```bash
lines=$(box::make_lines "a" "bc" "def")
box=$(box::exec "$lines" set_pad '*' normalize center set_pad '.' pad_lr 2 2 pad_tb 1 1)
box::out "$box"
# Output:
# .........
# ..*a**...
# ..*bc*...
# ..def....
# .........
```

### Stacking boxes

```bash
# Vertical stack
box1=$(box::exec "$(box::make_lines "Top")" normalize left align_lr center 10)
box2=$(box::exec "$(box::make_lines "Bottom")" normalize left align_lr center 10)
box::out "$(box::stack_tb "$box1" "$box2")"

# Horizontal stack
left=$(box::exec "$(box::make "A" "B" "C")" pad_lr 1 1)
right=$(box::exec "$(box::make "1" "2" "3")" pad_lr 1 1)
box::out "$(box::stack_lr "$left" "$right")"
```

### Complex layout

```bash
lines1=$'a\nbc\ndef'
lines2=$'1zx\n2'

box1=$(box::exec "$lines1" set_pad '*' normalize center set_pad '.' pad_lr 2 2 pad_tb 1 1)
box2=$(box::exec "$lines2" set_pad '*' normalize center set_pad '.' align_lr center 7 align_tb center 4)

box::out "$(box::stack_tb "$box1" "$box2")"
```
