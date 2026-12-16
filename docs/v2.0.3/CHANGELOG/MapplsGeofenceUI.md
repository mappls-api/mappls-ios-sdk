# Changes to the MapplsGeofenceUI SDK for iOS

## 2.0.1 - 14 Dec, 2026

### Added
- Method provisioning check using `MapplsAuthAdapter` from MapplsAPICore. If the geofence plugin is not provisioned for the credentials in use, property setters and shape methods log "Method Not Provisioned" and do nothing.

### Changed
- Updated dependencies to MapplsAPICore 2.1.6, MapplsAPIKit 3.0.10 and MapplsMap 7.0.1.
- Swift Package Manager dependency URLs moved to the `mappls-api` GitHub organization (`mappls-api-core-ios-distribution`, `mappls-api-kit-ios-distribution`, `mappls-map-ios-distribution`).
- `MapplsGeofenceViewDelegate.shouldEnableDragging(controlPoint:)` no longer has a default implementation. Classes conforming to the delegate must implement it (return `nil` to keep the previous behavior).
- Sample app moved to `sample/`, and hardcoded keys were removed from it. Set your own keys in `AppDelegate.swift` before running it.

## 1.0.7 - 21 Oct, 2026

### Changed
- Updated to the latest dependencies.

## 1.0.4 - 08 Oct, 2026

### Changed
- Updated to the latest dependencies.

## 1.0.3 - 24 Dec, 2026

### Changed
- Added a delegate method to stop dragging. 

## 1.0.2 - 25 Feb, 2022

### Changed
- 'bitcode' disabled to support Xcode 15. |

## 1.0.1 - 01 Nov, 2022

### Changed

- Bug fixes due to dependency of APIKit version 2.0.7

## 1.0.0 - 14 Jun, 2022

### Changed

- Initial release as per Mappls branding.
