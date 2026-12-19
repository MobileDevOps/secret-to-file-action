# Changelog

All notable changes to this project will be documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/) and this project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [2.0.1] - 2026-12-19

### Added

- License, Dependabot configuration, issue forms, support and changelog files
- Test that invalid base64 fails the step

### Changed

- Development tools updated: ESLint 10, TypeScript 6, Vitest 5, esbuild 0.28

### Security

- Bundled `undici` updated to 6.29.2

## [2.0.0] - 2026-07-03

### Added

- Output `file-path` with the absolute path of the created file
- Nested filenames such as `sub/file.txt`

### Changed

- **Breaking:** runtime updated from `node16` to `node24`
- **Breaking:** empty or invalid base64 fails the step
- **Breaking:** a `filename` outside of `working-directory` is rejected
- Rewritten in TypeScript and bundled to `dist/`

## [1.0.0] - 2023-03-26

### Added

- Initial release

[Unreleased]: https://github.com/MobileDevOps/secret-to-file-action/compare/v2.0.1...HEAD
[2.0.1]: https://github.com/MobileDevOps/secret-to-file-action/compare/v2.0.0...v2.0.1
[2.0.0]: https://github.com/MobileDevOps/secret-to-file-action/compare/v1.0.0...v2.0.0
[1.0.0]: https://github.com/MobileDevOps/secret-to-file-action/releases/tag/v1.0.0
