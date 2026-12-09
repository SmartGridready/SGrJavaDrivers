# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.3.1] - 2026-12-09

### Changed

- SGr dependencies are declared as version ranges; snapshots can be enabled per dependency via `-Psnapshots=...`
- non-SGr dependencies are constrained to their current minor version


## [2.3.0] - 2025-10-27

### Added

- added Javadoc code documentation
- uses updated driver API, but no support for RTU over TCP


## [2.2.0] - 2025-02-10

### Changed

- adapted to updated driver API


## [2.1.0] - 2024-11-28

### Added

- supports ServiceLoader
- supports Modbus UDP

### Changed

- uses `java-library` plugin in build.
- added build parameter to use snapshots of SGr dependencies.
- set libraries as `api` dependencies, when they are exposed in interfaces.
- refactored driver classes
- fixed license (should be GPL v3, not BSD)


## [2.0.0] - 2024-10-08

### Changed

- Refactored according to driver interfaces.
- Connection parameters are given in constructor.


## [1.1.0] - 2024-06-28

### Added

- Initial official release.


## Note about Releases prior to 1.1.0

Releases prior to version 1.1.0 were created in a different package namespace
and were never meant to be used in production.
