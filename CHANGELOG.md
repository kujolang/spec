# Changelog

## [Unreleased]

## [1.0.3] - 2026-12-22

- Verify the CLI and release gates with Kujo 1.11.0.
- Preserve conversion errors and existing outputs on failure. Accept verified working-directory aliases.

- Check resolved write destinations even when output files or directories are missing.
- Validate and cache the same bounded conversion input, and publish cache entries atomically.
- Preserve unusual CI filenames through discovery, JSON reports, and GitHub annotations.
- Install the startup module with the shell, npm, and Homebrew entry points. Run the container CLI in the mounted project directory.

## [1.0.2] - 2026-10-21

- Update Node.js requirements for package and release tooling.
- Preserve task-contract, safe-write, path-boundary, completion, and export compatibility.

## [1.0.1] - 2026-08-30

- Hardened interactive YAML creation and graph-label escaping for untrusted spec content.
- Made render and export commands fail clearly when the Kujo runtime fails or emits no output.
- Aligned fast batch validation with schema limits and eliminated false-success exit-code wrapping.
- Batched `validate-all` path checks, reducing the 100-file local benchmark from 39.82s to 0.92s on the audited host.
- Isolated conversion caches by user and rejected symlink cache directories.
- Required SHA-256 verification when Docker builds download a Kujo runtime binary.
- Installed the pinned Kujo v1.1.0 release in hosted Linux/macOS CI from repository-owned checksums.
- Removed hosted-runner assumptions from tests and made installation create a missing destination directory.

## [1.0.0] - 2026-08-08

- Declared the task-contract schema, CLI, safe-write controls, and export formats stable.
- Aligned package, launcher, installer, formula, and contract version metadata at 1.0.0.
- Retained strict validation, path-boundary, completion-parity, benchmark, and release-quality gates.
