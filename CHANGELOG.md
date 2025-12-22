# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.0] - 2025-12-22

### Added
- `Default` implementation for `ProbeConfig` for easier configuration
- Re-exports of commonly used types at crate root for better ergonomics
- Comprehensive library usage examples in README
- Doc examples for key API functions (`probe_command`, `discover_subcommand_hierarchy`, `discover_all_subcommands`)

### Changed
- Improved API ergonomics - commonly used types now available directly from `helpprobe::`
- Enhanced README with multiple library usage examples covering all major features
- Better developer experience with `ProbeConfig::default()` for quick setup

### Fixed
- Fixed zsh completion generation to wrap logic in function to prevent history issues

## [0.1.0] - 2024-12-22

### Added
- Initial release with comprehensive CLI discovery capabilities
- Command help text parsing with heuristic extraction
- Support for multiple help text formats (clap, GNU, custom)
- Structured output in JSON format
- Shell completion generation (Bash, Zsh, Fish, PowerShell, NuShell)
- Automatic help flag detection - automatically tries common help flags when none are detected
- NuShell completion support using `extern` command format
- Command builder code generation (Rust, Python, JavaScript, TypeScript)
- API documentation generation (Markdown, HTML, OpenAPI, JSON Schema)
- Command validation with detailed error reporting
- Recursive subcommand discovery
- Caching system with version detection
- Environment variable discovery
- Validation rules extraction
- Examples extraction from help text
- Argument type inference (path, URL, email, number)
- Enhanced option metadata (types, defaults, choices)
- Subcommand hierarchy with full path tracking
- Comprehensive test suite (69 tests covering all modules)
- Full API documentation with doc comments

### Features
- **Parsing**: Extracts options, arguments, subcommands, usage blocks
- **Metadata**: Option types, argument types, defaults, descriptions
- **Code Generation**: Shell completions, command builders, API docs
- **Validation**: Command validation with type checking
- **Discovery**: Recursive subcommand discovery
- **Caching**: File-based caching with expiration and version tracking

[Unreleased]: https://github.com/byezy/helpprobe/compare/v0.2.0...HEAD
[0.2.0]: https://github.com/byezy/helpprobe/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/byezy/helpprobe/releases/tag/v0.1.0

---

## Release Template

When creating a new release, use this template:

```markdown
## [X.Y.Z] - YYYY-MM-DD

### Added
- New features

### Changed
- Changes to existing functionality

### Deprecated
- Soon-to-be removed features

### Removed
- Removed features

### Fixed
- Bug fixes

### Security
- Security fixes
```

