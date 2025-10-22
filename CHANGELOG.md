# Changelog

All notable changes to this project will be documented in this file.

This file follows the principles of [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added

- Initialized `CHANGELOG.md` adopting Keep a Changelog format.
- Strict Markdown linting configuration via `.markdownlint.jsonc`.
- Pre-commit hook `markdownlint (strict)` to enforce style.
- Section 14 (Markdown Style & Linting) added to `copilot-instructions.md`.
- Changelog enforcement guidelines (Section 13) for release workflow.

### Changed

- Updated `copilot-instructions.md` examples to comply with markdown lint rules.


### Deprecated

### Removed

### Fixed

- Corrected markdown formatting issues (heading spacing, link style) in instructions and changelog after initial addition.


### Security

## [1.6.4] - 2025-10-22

### Added (historical baseline)

- Existing codebase prior to formal changelog adoption (historical entries may be backfilled).

<!--
Release process:
1. Move Unreleased entries under a new version header: `## [x.y.z] - YYYY-MM-DD`.
2. Remove empty categories for released versions.
3. Recreate full empty category set under a fresh Unreleased section.
4. Commit with message: `chore(release): x.y.z` (then create tag).
5. For breaking changes, prefix with `BREAKING:` or add a dedicated "### Breaking" subsection.
-->
