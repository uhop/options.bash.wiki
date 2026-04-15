# Release history

## 1.3.0 — 2026-04-15

- **`ansi-semantic.sh`** — new module providing semantic color globals (`ERROR`, `WARN`, `INFO`, `OK`) composed from base ANSI styles. Replaces the manual composition duplicated across client scripts.
- **`args_program_default_command`** — new global. When set, makes the command word optional; if no command matches on the command line, `args_command` is set to the default. The `--help` screen annotates the default with `(default)`.
- **`args_cleaned` strips the matched command word** — breaking change. `args::parse` now removes the command from `args_cleaned`, so scripts get clean positional args without manually shifting. The default-command case is unaffected.
- **`args_program_required_command` removed** — breaking change. The required/optional distinction is now inferred from `args_program_default_command` (no default = required, has default = optional). Two states instead of three; scripts that set `args_program_required_command="no"` must either add a default command or remove the line.
- **`deps.sh`** — new module. `deps::need <tool>...` asserts that external tools are on `$PATH`; missing tools are reported in one aggregate line prefixed with the program name and the script exits 1. Uses plain `echo`, so it is safe to source before any ANSI module; program name resolves via `${args_program_name:-${0##*/}}`, so it works before `args::program`.
- **Docs** — `AGENTS.md`, `ARCHITECTURE.md`, `llms.txt`, `README.md`, and wiki pages updated for all of the above.

## 1.2.0 — 2026-04-12

- **Bugfix: `args::parse` spaces** — positional arguments containing spaces are no longer corrupted. Removed `printf '%q'` double-escaping; `getopt` already handles quoting.
- **Bugfix: `args::try_help` standalone** — no longer crashes when `ansi.sh` is not loaded. Sniffs for `ansi::out` / `ansi::hyperlink` and falls back to plain `echo`.
- **Bugfix: `grep` on Mac** — fixed `grep` option incompatibility with BSD `grep`.
- **Bugfix: `args::completion::register`** — force-overwrites stale completion files.
- **`ansi::warn`**, **`string::warn`**, **`box::warn`** — new stderr output functions that return 0 (safe under `set -e`). Use `::warn` when you need to print to stderr without triggering `set -e`; `::err` still returns 1.
- **Bootstrap** — `git pull` now uses `--no-recurse-submodules` to skip the wiki submodule.
- **Tests** — expanded to 168 automated assertions (from ~120). New coverage: `warn`/`err` return codes, positional args with spaces/quotes/dollar signs, optional argument parsing, `args::try_help`.
- **Docs** — fixed incorrect dependency graph in ARCHITECTURE.md, added `::warn` to all docs and wiki pages.

## 1.1.0 — 2026-03-23

- **args-completion.sh** — bash completion script generation from `args.sh` registration data, with auto-registration via `args::on_options` hook, format-versioned completion files, and `--bash-completion` immediate option.
- **examples/** — code samples: bootstrap file, simple CLI tool, completion cleanup utility, rich output demo.
- **args::on_options** hooks simplified — called without arguments (same as `args::on_parse`).
- Bootstrap pattern renamed from `main.sh` to `bootstrap.sh`.

## 1.0.0 — 2026-03-21

Initial release.

- **ansi.sh** — ANSI escape codes via raw sequences: colors, styles, cursor control, hyperlinks, true color.
- **ansi-tput.sh** — alternative ANSI implementation via `tput`.
- **ansi-utils.sh** — shared ANSI utilities: color math, stripping, composing, output helpers.
- **string.sh** — string primitives: pad, clean, length, terminal-aware output.
- **box.sh** — text box layout engine: normalize, pad, align, stack multi-line strings.
- **args.sh** — CLI option and command parsing via `getopt`.
- **args-help.sh** — auto-generated colored help screen.
- **args-version.sh** — `--version` / `-v` handler.
- **test.sh** — built-in test harness with assertions and runner.
