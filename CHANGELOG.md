# Changelog

All notable changes to this project will be documented in this file.

The format is based on Keep a Changelog, and this project adheres to Semantic Versioning.

## [Unreleased]

### Added

- The IR-to-Brainfuck generator, moved out of flyingrobots/wesley#741 into its own repository. It runs on `wesley-core`'s public extension-generation API, pinned to Wesley commit `383b679f`, which removed the Law IR parameter from `ExtensionGenerationInputV1::new`.
- Strict lints (every clippy group set to deny), CI, Dependabot, and git hooks.
