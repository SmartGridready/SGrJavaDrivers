# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.1.1] - 2026-12-09

### Changed

- SGr dependencies are declared as version ranges; snapshots can be enabled per dependency via `-Psnapshots=...`
- non-SGr dependencies are constrained to their current minor version
- updated HiveMQ client to 1.4.2


## [2.1.0] - 2025-10-27

### Added

- added Javadoc code documentation

### Changed

- updated driver-api
- updated HiveMQ client and other dependencies


## [2.0.1] - 2025-04-14

### Fixed

- removed JSON dependency


## [2.0.0] - 2024-11-28

### Added

- ported HiveMQ driver over from CommHandler code base.
- supports ServiceLoader
- updated message filter handling


## Note about Releases prior to 2.0.0

Releases prior to version 2.0.0 were created as part of sgr-commhandler.
