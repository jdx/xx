# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

`xx` is a Rust utility library providing enhanced versions of common operations with better error handling. The library uses a feature-based architecture where optional functionality is gated behind Cargo features.

## Development Commands

This project uses [mise](https://mise.jdx.dev) for task management. All tasks are defined in `mise.toml`.

### Building
```bash
mise run build              # Build with all features
mise run build-release      # Build release with all features
```

### Testing
```bash
mise run test               # Run all tests with all features enabled
mise run t                  # Alias for test
```

Tests run with:
- `RUST_LOG=xx=trace` for detailed logging
- `RUST_TEST_THREADS=1` for sequential execution (required for tests that modify shared state)
- `--all --all-features --nocapture` flags

### Linting
```bash
mise run lint               # Run hk check (includes format check and clippy)
mise run l                  # Alias for lint
mise run format             # Format code with cargo fmt
```

### CI
```bash
mise run ci                 # Run lint + test (what CI runs)
mise run clean              # Clean build artifacts
```

### Pre-commit Hooks
The project uses `lefthook` for git hooks. Pre-commit automatically runs `mise run lint`.

### Single Test Execution
To run a specific test:
```bash
cargo test --all-features test_name -- --nocapture
# Or with logging:
RUST_LOG=xx=trace cargo test --all-features test_name -- --nocapture
```

## Architecture

### Error Handling Pattern
All errors use the `XXError` enum (defined in `src/error.rs`) which wraps errors with contextual information:
- `FileError(std::io::Error, PathBuf)` - includes the file path
- `GitError(std::io::Error, PathBuf)` - includes the repo path
- `ProcessError(std::io::Error, String)` - includes the command
- Feature-specific errors (ArchiveIOError, HTTPError, etc.)

The library exports `XXResult<T>` as a type alias for `Result<T, XXError>`.

Two convenience macros are provided:
- `error!()` - creates an XXError with formatting
- `bail!()` - returns early with an XXError

### Feature Gates
Core modules (always available):
- `file` - Enhanced file operations
- `process` - Process execution
- `git` - Git repository operations
- `env` - Environment variable parsing
- `context` - Context management
- `error` - Error types

Optional modules (behind features):
- `archive` (feature: `archive`) - Archive extraction with sub-features:
  - `archive_untar_gzip`, `archive_untar_bzip2`, `archive_untar_xz`
  - `archive_unzip`, `archive_ungz`
- `hash` (feature: `hash`) - SHA256 hashing
- `http` (feature: `http`) - HTTP client with tokio runtime
- `fslock` (feature: `fslock`) - File system locking
- `glob` functionality in `file` module (feature: `glob`)

### Module Patterns

Each module follows consistent patterns:

1. **Enhanced std wrappers**: Functions wrap std operations with better error messages
2. **Auto-parent creation**: Write operations create parent directories automatically
3. **Path context**: All errors include relevant paths in error messages
4. **Re-exports**: Modules re-export relevant std items (e.g., `pub use std::fs::*` in file module)

### Testing Structure

- Tests are embedded in each module using `#[cfg(test)] mod tests`
- Test data is in `test/data/` directory (archives, test files, etc.)
- Uses `test_log::test` for test logging
- Uses `tempfile::tempdir()` via helper in `src/test.rs` for temporary directories
- Uses `pretty_assertions` for better assertion output
- Uses `insta` for snapshot testing

### Important Implementation Details

1. **File operations** (`src/file.rs`):
   - `write()` and `append()` automatically create parent directories
   - `mkdirp()` is idempotent (returns Ok if directory exists)
   - `find_up()` searches parent directories for files
   - Unix-specific: `chmod()`, `make_executable()` (no-op on Windows)

2. **Process execution** (`src/process.rs`):
   - Uses `duct` library for process handling
   - Shell commands use `sh` on Unix, `cmd` on Windows

3. **Git operations** (`src/git.rs`):
   - Uses `process` module to shell out to git commands
   - `Git` struct wraps a repository path
   - `CloneOptions` uses builder pattern

## MSRV (Minimum Supported Rust Version)

The project targets Rust 1.89+, specified in `Cargo.toml` as `rust-version = "1.89"`. CI verifies it with all features enabled.

## CI/CD

GitHub Actions workflows:
- `test.yml` - Runs `mise run ci` (lint + test)
- `msrv.yml` - Validates MSRV compliance
- `start-release.yml` and `release-please.yml` - Release the crate, see below

## Releases

Never tag, publish or bump the version by hand. `start-release.yml` cuts `release/<version>` from the newest commit on `main` that passed CI, daily if a release is due (`communique.toml`) or by hand. It starts `release-please.yml` on `main`, which tests that commit and calls communique's shared workflow. That writes the notes, has the changes reviewed, waits for the maintainer in the environment `release`, publishes, and merges the release back with a merge commit. The name `release-please.yml` is bound to crates.io's trusted publishing; it doesn't use release-please.

- Other pull requests can merge meanwhile. They go into the next release.
- Never squash or rebase a release pull request, never force-push its branch, and never merge it by hand: the tag has to stay in `main`'s history.
- The version comes from the conventional commits since the last release: `feat` raises the minor version, `!` the major one, anything else that changes the crate the patch version. Nothing checks that a title fits the API changes, so get it right.
- If a check of the release fails, fix it on `main`, and once CI has passed there, run `start-release.yml` with `replace`. Without it, a release whose pull request passed is kept as it is. If the version changes by that, close the old release pull request first. If publishing stops halfway, repeat the failed jobs of that run.
- If the merge back conflicts with `main` after publishing, repeating the job doesn't help. Resolve the conflict on the release branch with a merge of `main`, push it, and run `release-please.yml` on `main` again with that branch. It publishes nothing twice: it tests the branch and merges it back.

## Code Style

- Use descriptive function documentation with Args/Returns/Errors/Example sections
- Include inline examples in doc comments
- Use `debug!()` and `trace!()` logging for diagnostics
- Prefer `PathBuf` over `Path` for storage, `AsRef<Path>` for parameters

## Replies about fixes

When you reply to someone about a fix for a problem they reported, end the reply with this text, above any AI disclosure: "If this works for you, a 👍 is all we need. No need to write up what you tested or how the fix works. If something's still broken or you need something else, say so in the first line, and put any supporting detail in a `<details>` block." Don't list what you haven't tested unless the maintainer needs that person to check it.
