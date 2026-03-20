# args-version.sh

Simple `--version` / `-v` handler. Prints the program name and version, then exits.

**Bash requirement:** 4.0+
**Dependencies:** none (uses `args_program_name` and `args_program_version` globals from [args.sh](./args.sh))
**Include guard:** `args::option::version`

## Usage

```bash
source "/path/to/options.bash/args.sh"
source "/path/to/options.bash/args-version.sh"

args::program "my-tool" "1.0.0" "Does useful things"
args::option "-v, --version" "Show version"

args::parse "$@"
# -v or --version triggers args::option::version automatically
```

## Functions

### args::option::version

Print `"name version"` to stdout and exit with code 0.

```bash
# Output: my-tool 1.0.0
```

### args::option::v

Alias for `args::option::version`.

## Notes

This module is intentionally minimal. If you need a more elaborate version display (e.g., with build info or copyright), define your own `args::option::version` function before sourcing this module, or after sourcing to override it.

```bash
source args-version.sh

# Override with custom version display
args::option::version() {
  echo "${args_program_name} ${args_program_version}"
  echo "Copyright (c) 2025 My Company"
  echo "License: BSD 3-Clause"
  exit 0
}
```
