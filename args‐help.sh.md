# args-help.sh

Auto-generated colored help screen from [args.sh](./args.sh) option definitions. Provides the `args::option::help` handler triggered by `-h` / `--help`.

**Bash requirement:** 4.0+
**Dependencies:** [ansi.sh](./ansi.sh), [string.sh](./string.sh), [box.sh](./box.sh) (auto-loaded)
**Include guard:** `args::option::help`

## Usage

```bash
source "/path/to/options.bash/args.sh"
source "/path/to/options.bash/args-help.sh"

args::program "my-tool" "1.0.0" "Does useful things"
args::option "-h, --help" "Show help"
args::option "--output, -o" "Output file" "file"
args::option "build" "Build the project"

args::parse "$@"
# -h or --help triggers args::option::help automatically
```

## Functions

### args::option::help

Print a formatted, colored help screen and exit with code 0. This function is triggered automatically when `-h` or `--help` is parsed as an immediate option.

The help screen includes:
1. **Header line:** program name (bold cyan), version (cyan), description.
2. **Custom header:** `args_program_header` if set.
3. **Usage:** auto-generated or custom (`args_program_usage`).
4. **Options section:** all registered options with descriptions.
5. **Commands section:** all registered commands with descriptions. The default command (if `args_program_default_command` is set) is annotated with *(default)*.
6. **Footer:** `args_program_footer` or URL if set.

### args::option::h

Alias for `args::option::help`.

### args_help_format_option OPTION HAS_ARG ARG_OPTIONAL

Internal function that formats a single option for display. Handles:
- Flags (no argument): shown as `--flag`.
- Required argument: shown as `--option=<arg>` (long) or `-o<arg>` (short).
- Optional argument: shown as `--option[=arg]` (long) or `-o[arg]` (short).

## Help layout styles

Set `args_program_help_style` before calling `args::parse`:

### Grid style (default)

Options and descriptions side-by-side with 4-space gap:

```
Options:
  -h, --help          Show help
  -o, --output=<file> Output file
  -n, --dry-run       Preview without executing

Commands:
  build               Build the project
  test <suite>        Run tests
```

Multi-line descriptions use `box::stack_lr` for alignment.

### List style

Option name on one line, description indented below:

```
Options:
  -h, --help
      Show help
  -o, --output=<file>
      Output file

Commands:
  build
      Build the project
```

## Style globals

Override these to customize help screen colors. Set after sourcing `args-help.sh`.

| Variable | Default | Used for |
|---|---|---|
| `args_help_bold` | bold | Emphasis |
| `args_help_italic` | italic | Missing descriptions, optional args |
| `args_help_reset` | reset_all | Reset after styled text |
| `args_help_section` | bold + green | Section headers ("Usage:", "Options:", "Commands:") |
| `args_help_program` | bold + cyan | Program name |
| `args_help_version` | cyan | Version string |
| `args_help_command` | magenta | Command names |
| `args_help_command_arg` | italic + magenta | Command argument placeholders |
| `args_help_option` | cyan | Option names |
| `args_help_option_arg` | italic + cyan | Option argument placeholders |

```bash
source args-help.sh

# Override: use yellow for section headers
args_help_section="$(ansi::make bold yellow)"
```

## Customization

### Custom usage text

```bash
source box.sh

args_program_usage="$(box::make \
  "my-tool [options] build [target]" \
  "my-tool [options] test [suite]" \
  "my-tool --version")"
```

### Header and footer

```bash
args_program_header="A powerful deployment tool.\nSupports multiple environments."
args_program_footer="Report bugs to: https://github.com/example/my-tool/issues"
```

### URL-based footer

If `args_program_footer` is empty but `args_program_url` is set (via `args::program`), the help screen shows:

```
For more information visit: <url>
```

The URL is rendered as an [OSC 8 hyperlink](https://github.com/Alhadis/OSC8-Adoption) in supporting terminals.
