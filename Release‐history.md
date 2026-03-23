# Release history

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
