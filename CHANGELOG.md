# Changelog

All notable changes to the Divctor API are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- `width` and `height` chart parameters: draw a chart on the canvas you choose (width 300 to 2000, height 240 to 2000; defaults 800x500). The layout is recalculated for the requested size and text keeps its font size, so a chart stays readable in a narrow column. Out-of-range or non-integer values return `400 INVALID_DATA` before any charge. Documented on the Chart API page and in `openapi.yaml`.

<!--
Sections used by Keep a Changelog:
### Added
### Changed
### Deprecated
### Removed
### Fixed
### Security
-->

## Notes

- The API version is published in [`openapi.yaml`](openapi.yaml) under `info.version` (currently `2.1.0`).
- No API release has been published yet, so there are no released entries.
