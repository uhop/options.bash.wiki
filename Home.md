# options.bash

[![CI][ci-img]][ci-url]

[ci-img]: https://github.com/uhop/options.bash/actions/workflows/tests.yml/badge.svg
[ci-url]: https://github.com/uhop/options.bash/actions/workflows/tests.yml

`options.bash` is a pure Bash library for building CLI utilities with rich terminal output and option parsing. It requires Bash 4.0+ and has zero external dependencies beyond coreutils and `getopt`.

For AI assistants: see [llms.txt](https://raw.githubusercontent.com/uhop/options.bash/main/llms.txt) for LLM-optimized documentation.

Major features:

- **Zero external dependencies** — pure Bash, no Python, no Node, no compiled binaries.
- **Rich terminal output** — colors, styles, cursor control, hyperlinks, true color support.
- **Option parsing** — wraps `getopt` with a clean API for options, commands, and arguments.
- **Auto-generated help** — colored help screens built from your option definitions.
- **Box layout engine** — normalize, pad, align, and stack multi-line text blocks.
- **Terminal-aware output** — ANSI codes are automatically stripped when piped to files.
- **Include guards** — modules can be sourced multiple times safely.
- **Auto-dependency resolution** — modules load their own dependencies.

# Quick start

Clone or add as a sparse worktree:

```bash
git clone https://github.com/uhop/options.bash.git
```

Source the modules you need:

```bash
#!/usr/bin/env bash
set -euo pipefail

LIB_DIR="/path/to/options.bash"
source "${LIB_DIR}/args.sh"
source "${LIB_DIR}/args-help.sh"
source "${LIB_DIR}/args-version.sh"

args::program "my-tool" "1.0.0" "Does useful things"
args::option "-v, --version" "Show version"
args::option "-h, --help" "Show help"
args::option "--output, -o" "Output file" "file"
args::option "build" "Build the project"

args::parse "$@"
```

# Search

&#128269; **[Search this wiki](https://uhop.github.io/wiki-search/app/?wiki=uhop/options.bash)** &mdash; ranked, deep-linked search via [wiki-search](https://github.com/uhop/wiki-search); [install the bookmarklet](https://uhop.github.io/wiki-search/) to search in place. Fallback: [GitHub wiki search](https://github.com/search?q=repo%3Auhop%2Foptions.bash&type=wikis).

# Documentation

The library is organized into independently sourceable modules:

**Terminal output:**

- [ansi.sh](./ansi.sh) — ANSI escape codes via raw sequences (bash 4.0+). The primary ANSI module.
- [ansi-tput.sh](./ansi‐tput.sh) — alternative ANSI implementation via `tput` (bash 4.3+).
- [ansi-utils.sh](./ansi‐utils.sh) — shared ANSI utilities: color math, stripping, composing, output helpers.
- [ansi-semantic.sh](./ansi-semantic.sh) — semantic color globals: ERROR, WARN, INFO, OK.

**Text layout:**

- [string.sh](./string.sh) — string primitives: pad, clean, length, output helpers.
- [box.sh](./box.sh) — text box layout engine: normalize, pad, align, frame, stack multi-line strings.

**Option parsing:**

- [args.sh](./args.sh) — CLI option and command parsing via `getopt`.
- [args-help.sh](./args‐help.sh) — auto-generated colored help screen.
- [args-version.sh](./args‐version.sh) — `--version` / `-v` handler.
- [args-completion.sh](./args‐completion.sh) — bash completion script generation.

**Dependency checks:**

- [deps.sh](./deps.sh) — assert or probe external tools on `$PATH`.

**Testing:**

- [test.sh](./test.sh) — built-in test harness: assertions, colored output, runner.

**Examples:** [`examples/`](https://github.com/uhop/options.bash/tree/main/examples) — bootstrap, simple tool, cleanup utility, rich output.

# Module layers

```
┌─────────────┐  ┌───────────────┐  ┌─────────────────┐
│  args-help  │  │ args-version  │  │ args-completion │  ← high-level handlers
├─────────────┤  └───────┬───────┘  └─────────────────┘
│   args.sh   │          │                               ← option/command parsing
├─────┬───────┘          │
│     │                  │
│  ┌──┴──────┐  ┌────────┘
│  │ box.sh  │  │
│  ├─────────┤  │
│  │ ansi.sh │  │                     ← terminal output (pick one)
│  │   —or—  │  │
│  │ ansi-   │  │
│  │ tput.sh │  │
│  ├─────────┤  │
│  │ ansi-   │◄─┘                     ← shared ANSI utilities
│  │ utils.sh│
│  ├─────────┤
│  │ ansi-   │                        ← semantic colors (ERROR, WARN, INFO, OK)
│  │semantic │
│  ├─────────┤
│  │string.sh│                        ← string primitives
│  └─────────┘
```

`ansi.sh` and `ansi-tput.sh` are **mutually exclusive** — source only one.

# Key conventions

- `set -euo pipefail` at the top of every module.
- Functions use `module::submodule::name` naming (e.g., `ansi::fg`, `box::exec`, `string::pad`).
- Use `ansi::out` / `box::out` / `string::out` instead of raw `echo` for terminal-safe output.
- Warning functions (`::warn`) write to stderr and return 0 — safe under `set -e`.
- Error functions (`::err`) write to stderr and return 1 — use `|| true` to suppress.
- Set `ANSI_NO_SIMPLE_COMMAND_NAMES=1` before sourcing to suppress global color/style names.

# Formalities

The project is distributed under the BSD 3-Clause license.

- [GitHub repository](https://github.com/uhop/options.bash)
- [Architecture](https://github.com/uhop/options.bash/blob/main/ARCHITECTURE.md)
- [Release history](./Release‐history)
