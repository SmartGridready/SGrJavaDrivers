# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.1] - 2026-12-09

### Changed

- SGr dependencies are declared as version ranges; snapshots can be enabled per dependency via `-Psnapshots=...`
- non-SGr dependencies are constrained to their current minor version
- updated j2mod to 3.4.0


## [1.1.0] - 2025-10-27

### Added

- added Javadoc code documentation
- added support for RTU over TCP
- added support for timeout parameter

### Changed

- updated driver-api
- updated other dependencies


## [1.0.0] - 2025-02-10

### Added

- implementation of driver interface to j2mod library
- supports Modbus RTU (serial) and TCP
- supports Modbus RTU with ASCII encoding
