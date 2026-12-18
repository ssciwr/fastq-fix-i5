# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.0] - 2026-12-18
### Added
- Pre-compiled binaries for aarch64 Linux, x86_64 (Intel) macOS and aarch64 Windows

### Changed
- Better error messages which include the record and line number
- Exit silently with status 0 if the output pipe is closed early (e.g. `| head`)

## [1.0.0] - 2026-01-20
First official release.
