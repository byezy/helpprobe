# helpprobe

[All projects](../../WORKSPACE.md)

Project record for this tree, reviewed 19 November 2026. Git facts are from this machine at review time, taken before this file was added.

| | |
|---|---|
| Path | `~/development/tools/helpprobe` |
| Kind | Tool or library |
| Stack | Rust |
| Repo | byezy/helpprobe |
| State | clean, in sync, 2025-12-22 |

## What it is

Rust CLI that turns a program's help text into structured data.

A comprehensive CLI tool discovery and automation framework that extracts structured information from command help text. Transform any CLI tool's help output into machine-readable data for automation, scripting, documentation generation, and IDE integration.

Source of the description: `README.md`.

## Repository and code state

This folder is its own git repository.

- Branch: `main`
- Upstream: `origin/main`
- Remote: https://github.com/byezy/helpprobe.git
- Ahead / behind: 0 ahead, 0 behind
- Commits: 2
- Latest commit: 2025-12-22 `8450061` Release v0.2.0: API improvements and enhanced documentation
- Working tree: clean

## Review

Second pass on 16 November 2026. How this was judged, and how to refresh it, is in [_workspace/review/README.md](../../_workspace/review/README.md).

Depth for this pass: a file census, the test filenames, the README, and the git snapshot. Tests were not executed. There is no coverage percentage.

**Tests.** First-party source census: 11 source files, 7 test-like files. The count skips `node_modules`, build output, `.svelte-kit`, `third_party`, and rustdoc dumps. Shell, Markdown, and YAML are not in the source count. Runners seen: Cargo.toml. Sample test files: `api_docs_tests.rs`, `builder_tests.rs`, `cache_tests.rs`, `completion_tests.rs`.

**Code quality.** Test files are present (7 beside 11 source files). That ratio is not a coverage figure: UI and platform files inflate the source count, and a few focused tests can still cover the domain.

**Risks.** Git snapshot shows nothing more urgent than the test notes above.
