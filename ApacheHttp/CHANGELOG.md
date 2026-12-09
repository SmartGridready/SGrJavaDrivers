# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.2.1] - 2026-12-09

### Changed

- SGr dependencies are declared as version ranges; snapshots can be enabled per dependency via `-Psnapshots=...`
- non-SGr dependencies are constrained to their current minor version
- updated Apache HttpClient to 5.6.5


## [2.2.0] - 2025-10-27

### Changed

- updated driver-api
- updated Apache HttpClient to 5.5 and other dependencies


## [2.1.1] - 2025-05-20

### Added

- added Javadoc code documentation

### Changed

- updated driver-api which includes bugfix for HTTP status code


## [2.1.0] - 2025-04-14

### Added

- added option to disable SSL certificate validation

### Changed

- updated driver-api


## [2.0.0] - 2024-11-28

### Added

- ported REST driver over from CommHandler code base.
- added URI builder.
- supports ServiceLoader


## Note about Releases prior to 2.0.0

Releases prior to version 2.0.0 were created as part of sgr-commhandler.
