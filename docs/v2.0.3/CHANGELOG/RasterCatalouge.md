# Changes to the MapplsRasterCatalogue SDK for iOS

## 1.0.2 - 16 Dec, 2026

### Changed

- Updated dependencies:
  - `MapplsAPICore` to `2.1.6`
  - `MapplsAPIKit` to `3.0.10`
  - `MapplsMap` to `7.0.1`
- `MapplsMap` is now resolved from the `mappls-map-ios-distribution` repository instead of `mappls-map-ios-distribution-base`.

### Removed

- CocoaPods distribution (podspec and publishing pipeline). The SDK is distributed through Swift Package Manager.

## 1.0.1 - 09 Oct, 2026

### Added

- Support for Mappls Authorization 2.0 (OAuth based authentication).

### Changed

- Re-structured the project and added Swift Package Manager (SPM) support.
- Updated dependencies:
  - `MapplsAPICore` to `2.1.4`
  - `MapplsAPIKit` to `3.0.8`
  - `MapplsMap` to `6.1.5`

## 0.1.0 - 15 Jul, 2022

### Changed

- Initial Mappls release.
