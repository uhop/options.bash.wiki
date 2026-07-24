# deps.sh

Check that external command-line tools are installed. Two functions: [`deps::need`](#depsneed) asserts — fails loud and early with a single concise diagnostic, no retries, no recovery, no prompting; [`deps::have`](#depshave) probes — a silent 0/1 predicate for soft fallbacks.

**Bash requirement:** 4.0+
**Dependencies:** none (uses `args_program_name` from [args.sh](./args.sh) if available, otherwise falls back to `${0##*/}`)
**Include guard:** `deps::need`

## Usage

```bash
source "/path/to/options.bash/deps.sh"

# Hard dependency — fail early in the preamble.
deps::need jq curl

# Optional / lazy — only check on the code path that needs the tool.
case "$args_command" in
  encrypt) deps::need age ;;
  compress) deps::need zstd ;;
esac

# Soft fallback — probe without failing.
if deps::have bat; then bat "$file"; else cat "$file"; fi
```

## Functions

### deps::need

```bash
deps::need TOOL...
```

Verify that each `TOOL` is on `$PATH` via `command -v`. On success: silent, exit 0. On failure: print one line to stderr listing every missing tool in the order they were given, then `exit 1`.

The error line is prefixed with `${args_program_name:-${0##*/}}:`, so:

- After `args::program` has been called, the prefix is the registered program name.
- Before `args::program` (or in scripts that never source `args.sh`), the prefix is the script's basename.

Called with zero arguments, `deps::need` is a silent no-op.

Example output when `jq` and `age` are missing:

```text
my-tool: required tool(s) not installed: jq age
```

### deps::have

```bash
deps::have TOOL...
```

Silent predicate: return `0` when every `TOOL` is on `$PATH`, `1` at the first one that is not. Never prints, never exits — usable directly in conditionals under `set -e` (`if deps::have bat; then …`, `deps::have fzf && …`).

Called with zero arguments, `deps::have` returns 0 — mirroring `deps::need`'s zero-arg no-op.

```bash
if deps::have bat; then
  bat "$file"
else
  cat "$file"
fi
```

## Placement patterns

Three idiomatic places to put the check:

**Hard dependency — preamble.** Source the library and call `deps::need` before `args::program`. The check fires on every invocation, including `--help` and `--version`. This is intentional: a tool that can't run shouldn't pretend to report a version.

```bash
. ~/.local/share/libs/scripts/deps.sh
deps::need jq curl
args::program "my-tool" "1.0.0" "..."
```

**Optional / lazy dependency — at dispatch.** For multi-subcommand or multi-codec utilities, defer the check until the code path that needs the tool actually runs. Keep a small local lookup when there are several:

```bash
my_tool::codec_for() {
  case "$1" in
    gz)   echo gzip ;;
    zst)  echo zstd ;;
    age)  echo age ;;
  esac
}

deps::need "$(my_tool::codec_for "$ext")"
```

**Inline fallback — no library.** For utilities that deliberately don't source the options.bash library (slim wrappers, the library's own `vault-curl`-style helpers), open-code the same check inline so they stay dependency-free:

```bash
command -v jq >/dev/null 2>&1 || {
  echo "${0##*/}: required tool(s) not installed: jq" >&2
  exit 1
}
```

## Notes

- `deps.sh` uses plain `echo`, not `ansi::err`, so it is safe to call before any ANSI module is loaded. This is deliberate — hard-dep checks should run in the earliest preamble, before anything else.
- `deps::have` never prints and short-circuits at the first missing tool; use it for soft "use `bat` if present, else `cat`" fallbacks instead of inline `command -v` checks.
- The function short-circuits on the first missing tool's detection but still scans the whole list — the goal is one aggregate diagnostic per invocation, not one error per tool.
