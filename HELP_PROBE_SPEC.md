# Helpprobe Compatibility Specification

This document specifies the format that CLI tools should follow to ensure optimal discoverability and parsing by `helpprobe`.

## Overview

`helpprobe` uses heuristic parsing to extract structured information from help text. While it can handle many formats, following these guidelines will ensure maximum compatibility and accurate extraction of:

- **Usage information**
- **Options/flags** (with types, defaults, choices, argument names)
- **Subcommands** (with recursive discovery)
- **Arguments** (with types, required/optional, variadic)
- **Descriptions**
- **Examples** (from Examples/EXAMPLES sections)
- **Environment variables** (mapped to options)
- **Validation rules** (patterns, ranges, choices, formats)

## General Principles

1. **Consistency**: Use consistent formatting throughout help output
2. **Standard sections**: Use standard section headers (see below)
3. **Clear separation**: Use whitespace to clearly separate sections
4. **Indentation**: Use consistent indentation for subcommands and options

## Required Sections

### 1. Usage Section

**Format:**
```
Usage: <program> [OPTIONS] [SUBCOMMAND] [ARGS...]
```

**Guidelines:**
- Always include `[OPTIONS]` in the usage line, even if no global options exist
- Use square brackets `[]` for optional elements
- Use angle brackets `<>` for required arguments
- Use ellipsis `...` for variadic arguments
- Place the usage line near the top of help output

**Examples:**
```
Usage: mytool [OPTIONS] [SUBCOMMAND]
Usage: mytool [OPTIONS] <FILE> [OUTPUT]
Usage: mytool [OPTIONS] <PATTERN>...
```

**Current fren format:**
```
Usage: fren <SUBCOMMAND>...
```

**Recommended change:**
```
Usage: fren [OPTIONS] <SUBCOMMAND>...
```

### 2. Options Section

**Format:**
```
OPTIONS:
    -s, --short          Description of option
    --long-only          Description of long-only option
    -f, --file <FILE>    Option with argument
    --output=<PATH>      Option with equals-separated argument
```

**Guidelines:**
- Use header: `OPTIONS:`, `Options:`, or `options:` (case-insensitive)
- Indent option lines (typically 4 spaces or 1 tab)
- Format: `FLAGS    DESCRIPTION` with at least 2 spaces between flags and description
- Support both short (`-s`) and long (`--long`) flags
- Use `<PLACEHOLDER>` or `[PLACEHOLDER]` for arguments
- Use `{choice1|choice2|choice3}` for choice/enum options
- Use `=VALUE` format for equals-separated arguments: `--output=<PATH>`
- List global options in the main help, subcommand-specific options in subcommand help

**Examples:**
```
OPTIONS:
    -h, --help          Print help information
    -V, --version       Print version information
    -v, --verbose       Enable verbose output
    -f, --file <FILE>   Specify input file
    --output=<PATH>     Specify output path
```

**Current fren format:**
```
Options:
  --help                         Print help
  --version                      Print version
```

**Status:** ✅ Already correct format

### 3. Subcommands Section

**Format:**
```
SUBCOMMANDS:
    subcommand       Description of subcommand
    another          Another subcommand description
```

**Alternative formats (also supported):**
```
Commands:
    subcommand       Description
```

**Guidelines:**
- Use header: `SUBCOMMANDS:`, `Subcommands:`, `COMMANDS:`, or `Commands:` (case-insensitive)
- Also supports variations like `Management Commands:`, `Basic Commands:`, etc.
- Indent subcommand lines (typically 4 spaces or 1 tab)
- Format: `NAME    DESCRIPTION` with at least 2 spaces between name and description
- Do NOT include arguments in the subcommand name line (e.g., avoid `list <PATTERN>...`)
- Put arguments in the subcommand's own help output
- Can also detect subcommands in lists without explicit headers (e.g., "Some common commands are:")

**Examples:**
```
SUBCOMMANDS:
    build       Build the project
    run         Run the project
    test        Run tests
```

**Current fren format:**
```
Subcommands:
  list <PATTERN>...              List files matching patterns
  transform <PATTERN>            Transform file names using a pattern
```

**Recommended change:**
```
SUBCOMMANDS:
    list        List files matching patterns
    transform   Transform file names using a pattern
    validate    Validate a rename pattern
    rename      Rename files (applies immediately)
    template    Manage templates
    undo        Undo operations
    audit       View audit log
    interactive Apply rename interactively
```

**Note:** Move argument details (`<PATTERN>...`) to each subcommand's individual help output.

### 4. Subcommand-Specific Help

Each subcommand should have its own help output following the same format:

**Format:**
```
<Subcommand description>

Usage: <program> <subcommand> [OPTIONS] [ARGS...]

Arguments:
    <ARG>        Description of argument

Options:
    -o, --option    Description
```

**Guidelines:**
- Include a `Usage:` line for the subcommand
- Use `Arguments:` section for positional arguments
- Use `Options:` section for subcommand-specific options
- Follow the same formatting rules as main help

**Example (for `fren list`):**
```
List files matching patterns

Usage: fren list [OPTIONS] <PATTERN>...

Arguments:
    <PATTERN>...    Search patterns (glob patterns, e.g., "*.txt")

Options:
    --recursive              Recursively search subdirectories
    --exclude <EXCLUDE>...   Exclude files matching these patterns
    --fullpath               Display full paths instead of just filenames
    --rename <PATTERN>       Chain to rename command with this pattern
    --overwrite              Overwrite existing files (when using --rename)
    --yes                    Skip confirmation prompt (when using --rename)
    -h, --help               Print help
```

**Current fren format:**
```
List files matching patterns

Usage: fren list <PATTERN>... [OPTIONS]

Arguments:
  <PATTERN>...  Search patterns (glob patterns, e.g., "*.txt")

Options:
      --recursive    Recursively search subdirectories (supports ** glob pattern)
      --exclude <EXCLUDE>...  Exclude files matching these patterns
```

**Recommended changes:**
1. Move `[OPTIONS]` before arguments in usage: `Usage: fren list [OPTIONS] <PATTERN>...`
2. Ensure consistent indentation (4 spaces or tabs)
3. Add `-h, --help` to options list

## Section Ordering

Recommended order for main help:

1. Program description (optional)
2. `Usage:` line
3. `OPTIONS:` section (if any global options)
4. `SUBCOMMANDS:` section (if any subcommands)
5. `EXAMPLES:` section (optional)
6. Additional sections (optional)

## Formatting Details

### Indentation
- Use consistent indentation (4 spaces recommended, or 1 tab)
- Indent continuation lines more than the base indentation

### Spacing
- Use at least 2 spaces between flags/names and descriptions
- Use blank lines to separate major sections
- Don't use excessive blank lines (1-2 max between sections)

### Case Sensitivity
- Section headers are case-insensitive: `OPTIONS:`, `Options:`, `options:` all work
- Be consistent within your tool for readability

### Special Characters
- Use `<>` for required arguments: `<FILE>`
- Use `[]` for optional arguments: `[OUTPUT]`
- Use `...` for variadic arguments: `<PATTERN>...`
- Use `|` for alternatives: `-p | --paginate` (supported but comma preferred)

## Common Patterns

### Flags with Arguments
```
-f, --file <FILE>       Input file
--output=<PATH>         Output path (equals format)
--config [FILE]         Optional config file
```

### Pipe-Separated Flags
```
-p, --paginate          Paginate output
```
(Prefer comma format: `-p, --paginate`)

### Boolean Flags
```
-v, --verbose           Enable verbose output
--no-color              Disable colored output
```

## Examples

### Complete Main Help Example
```
My Tool 1.0.0
A description of what the tool does

Usage: mytool [OPTIONS] [SUBCOMMAND]

OPTIONS:
    -h, --help          Print help information
    -V, --version       Print version information
    -v, --verbose       Enable verbose output
    -c, --config <FILE> Specify configuration file

SUBCOMMANDS:
    build       Build the project
    run         Run the project
    test        Run tests

EXAMPLES:
    mytool build
    mytool run --verbose
```

### Complete Subcommand Help Example
```
Build the project

Usage: mytool build [OPTIONS] [TARGET]

Arguments:
    [TARGET]    Build target (default: all)

Options:
    --release           Build in release mode
    --features <FEAT>   Enable features
    -h, --help          Print help
```

## Testing Compatibility

To test if your help output is compatible with helpprobe:

```bash
helpprobe <your-program> --help
```

Check that:
- ✅ Usage blocks are detected
- ✅ Options are extracted correctly (with types, defaults, choices)
- ✅ Subcommands are extracted correctly
- ✅ Arguments are extracted correctly (with types, required/optional)
- ✅ Descriptions are captured
- ✅ Examples are extracted (if present)
- ✅ Environment variables are discovered (if mentioned)
- ✅ Validation rules are extracted (if present)

## Fren-Specific Recommendations

Based on the current `fren` help output, here are specific recommendations:

### 1. Main Help (`fren --help`)

**Current:**
```
Usage: fren <SUBCOMMAND>...

Subcommands:
  list <PATTERN>...              List files matching patterns
  ...
```

**Recommended:**
```
Usage: fren [OPTIONS] <SUBCOMMAND>...

OPTIONS:
    -h, --help          Print help
    -V, --version       Print version

SUBCOMMANDS:
    list        List files matching patterns
    transform   Transform file names using a pattern
    validate    Validate a rename pattern
    rename      Rename files (applies immediately)
    template    Manage templates
    undo        Undo operations
    audit       View audit log
    interactive Apply rename interactively
```

**Changes:**
- Add `[OPTIONS]` to usage line
- Remove arguments from subcommand names (move to individual help)
- Use consistent capitalization (`SUBCOMMANDS:`)
- Ensure 2+ spaces between name and description

### 2. Subcommand Help (`fren list --help`)

**Current:**
```
Usage: fren list <PATTERN>... [OPTIONS]
```

**Recommended:**
```
Usage: fren list [OPTIONS] <PATTERN>...
```

**Changes:**
- Move `[OPTIONS]` before arguments (standard convention)
- Keep existing Arguments and Options sections (they're good!)

### 3. Inconsistent Subcommands

Some subcommands like `transform` and `template` have minimal help. Consider:

**For `fren transform --help`:**
```
Transform file names using a pattern

Usage: fren transform [OPTIONS] <RENAME_PATTERN>

Arguments:
    <RENAME_PATTERN>    Pattern to transform file names

Options:
    -h, --help          Print help
```

**For `fren template --help`:**
```
Manage templates

Usage: fren template [OPTIONS] <SUBCOMMAND>

SUBCOMMANDS:
    --list              List available templates
    --use <NAME>        Use a template pattern

Options:
    -h, --help          Print help
```

**Note:** The `--list` and `--use` pattern is unusual. Consider:
- Making them proper subcommands: `fren template list` and `fren template use <NAME>`
- Or document them as flags in the Options section

## Implementation Checklist

For the fren project, implement these changes:

- [ ] Update main usage line to include `[OPTIONS]`
- [ ] Remove arguments from subcommand names in main help
- [ ] Ensure consistent section headers (`SUBCOMMANDS:`, `OPTIONS:`)
- [ ] Update subcommand usage lines to put `[OPTIONS]` before arguments
- [ ] Add `-h, --help` to all Options sections
- [ ] Ensure consistent indentation (4 spaces recommended)
- [ ] Ensure at least 2 spaces between flags/names and descriptions
- [ ] Standardize help output for all subcommands
- [ ] Test with `helpprobe fren --help` and `helpprobe fren <subcommand> --help`

## Additional Notes

- helpprobe is designed to be flexible and handle many formats
- These guidelines ensure optimal parsing, but minor deviations may still work
- The most important aspects are:
  1. Having a `Usage:` line
  2. Using standard section headers
  3. Consistent formatting
  4. Clear separation between flags/names and descriptions

## Additional Features

`helpprobe` also extracts:

- **Examples**: From `Examples:` or `EXAMPLES:` sections
- **Environment Variables**: Detects environment variable mappings (e.g., "Can be set via $VAR")
- **Validation Rules**: Extracts validation constraints (ranges, patterns, choices, formats)
- **Argument Types**: Infers types from placeholders (`<FILE>`, `<PORT>`, `<URL>`, `<EMAIL>`)
- **Option Metadata**: Extracts option types (boolean, string, number, choice, path), defaults, and choices

## References

- helpprobe repository: https://github.com/byezy/helpprobe
- Test examples: `tests/parser_tests.rs` shows various formats that work well
- Documentation: https://docs.rs/helpprobe

