# Mappls iOS SDK 2.0.3

Documentation: [`docs/v2.0.3/README.md`](docs/v2.0.3/README.md)

## Updated SDKs since v2.0.2

- **MapplsAPICore** 2.1.2 → 2.1.6
- **MapplsAPIKit** 2.0.4 → 3.0.10
- **MapplsDirectionUI** 1.0.10 → 2.0.1
- **MapplsFeedbackKit** 2.0.0 → 3.0.2
- **MapplsGeoanalytics** 1.0.0 → 2.0.2
- **MapplsGeofenceUI** 1.0.1 → 2.0.1
- **MapplsNearbyUI** 1.0.1 → 2.0.3
- **MapplsUIWidgets** 1.0.10 → 2.0.3
- **RasterCatalouge** 1.0.2

## Changelog

### MapplsAPICore

#### 2.1.6 (22 Sep, 2026)

##### Changed

- Lowered the minimum iOS deployment target to iOS 13.0.

#### 2.1.5 (22 Sep, 2026)

##### Added

- Added NTP-based time synchronization. The SDK now obtains trusted wall-clock time from an NTP server at initialization using a lightweight, dependency-free SNTP client, making the authentication timestamp resilient to an incorrect device clock.
- The time source is re-synchronized automatically when the user manually changes the device clock.

##### Changed

- Server time is now resolved from the NTP offset first, falling back to the API response `Date` header and then raw device time when NTP is unavailable (for example when the network blocks UDP).

#### 2.1.4 (22 Sep, 2026)

##### Fixed

- Fixed the unique device identifier changing unexpectedly. It was stored in the keychain under the app's display name (`CFBundleName`), which is localizable, so renaming the app or running it in a different language produced a new identifier for the same installation.
- Fixed the unique device identifier being empty when `identifierForVendor` is unavailable, which happens when an app is launched in the background after a restart and before the device is first unlocked. An empty value was sent as `deviceId` during authentication and caused request security headers to be dropped. A value is now always returned.
- Fixed two devices reporting the same unique device identifier after an encrypted backup was restored onto a replacement device. The keychain entry is no longer included in backups.
- Fixed concurrent first-time calls to `getUniqueDeviceIdentifierAsString()` and `getDeviceFingerprint()` being able to return different identifiers.

##### Changed

- The keychain entry holding the unique device identifier is now namespaced to the SDK, so it can no longer collide with, or overwrite, an entry owned by the host app. Identifiers written by earlier versions are migrated automatically, so `deviceId` stays stable across the upgrade.
- The unique device identifier is now resolved once and reused, removing a keychain lookup from every outbound request.

#### 2.1.3 (30 jun, 2026)

##### Fixed

- Fixed a potential deadlock in `MapplsAccountManager` and `MapplsSharedInfoManager` when sharedManager was first accessed from a background thread during initialization.

### MapplsAPIKit

#### 3.0.10 (27 Oct, 2026)

##### Added
- Added Objective-C support for the Route Reported Event Summary response models: `MapplsRouteReportedEventSummaryResponse`, `MapplsRouteReportedEventSummary`, `MapplsRouteParentCategory`, and `MapplsReportedEventSummary` are now `@objc` / `@objcMembers`.
- Added documentation comments to the Route Reported Event Summary models.
- Added Route Reported Event Summary API documentation to the README.
- Sample app: added a "Route Report Summary" demo that shows reported events along the route as map markers using the icon images returned by the API, with configurable request options and a JSON response viewer.

##### Changed
- Optional Swift value types (`Int?`, `Double?`, `Bool?`) in the report summary models, such as `routeIndex`, `parentCategory`, `latitude`, `longitude`, `nodeIdx`, `usersCount`, `expiry`, `parentCategoryId`, `childCategoryId`, `directionsVisibility`, `greenTime`, and `redTime`, are exposed to Objective-C as `NSNumber?` under the same property names. The Swift API is unchanged.

##### Fixed
- Fixed `MapplsRouteReportedEventSummaryResponse.encode(to:)` encoding `routes` twice and writing `null` for missing values. It now uses `encodeIfPresent`.

#### 3.0.9 (25 Sep, 2026)

##### Added
- Added support for `MapplsAPICore` 2.1.6.

##### Changed
- Improvements and bug fixes.

#### 3.0.8 (24 Sep, 2026)

##### Added
- Added a `responseLanguage` option to `MapplsNearbyAtlasOptions`, `MapplsTextSearchAtlasOptions`, and `MapplsPOIAlongTheRouteOptions` to request the response in a specified language.
- Added a `lang` property to the AutoSuggest (`MapplsAutoSuggestLocationResults`) and Nearby (`NearbyResult`) responses indicating the language of the returned results.
- Added an `isKeyword` property to `MapplsPlaceExplanation`.

##### Changed
- Renamed the `searchType` request parameter to `global` in `MapplsAutoSearchAtlasOptions`, `MapplsNearbyAtlasOptions`, `MapplsAtlasGeocodeOptions`, and `MapplsReverseGeocodeOptions`.

##### Removed
- Removed the unused internal `AutoSuggestResult` struct.

#### 3.0.7 (07 Sep, 2026)

##### Added
- Multi-Lane Guidance.
- Introduced validIndication property to evaluate and represent valid maneuver indications for individual lanes.

#### 3.0.6 (25 Jun, 2026)

##### Added
- Added support for the Odia language.

#### 3.0.5 (03 Jun, 2026)

##### Added
- Added the Nearby Reverse Geocode API.
- Added the Transit Planner API.

#### 3.0.0 (04 Jun, 2025)

##### Changed
- Updated the minimum iOS deployment target to 13.0.
- Revised the authentication and authorization mechanism.

### MapplsDirectionUI

#### 2.0.1 (10 Dec, 2026)

##### Added
- Added `resetDirectionsUI()` in `MapplsDirectionViewController`.
- Added `mapplsPinModuleAccessKey` in `MapplsDirectionUIConfiguration` to resolve waypoints supplied as a Mappls Pin.
- Added `lmsAuthKey` in `MapplsDirectionUIConfiguration` to override the analytics auth key.
- Added a privacy manifest (`PrivacyInfo.xcprivacy`) declaring location collection and `UserDefaults` access.
- Added accessibility labels for the map control buttons.

##### Changed
- `restDirectionsUI()` is deprecated, use `resetDirectionsUI()` instead.
- The request URL is no longer logged in release builds.
- Base URL settings are now validated and ignored unless they are absolute URLs with a scheme.
- Minimum deployment target is now declared consistently as iOS 13.0.

##### Fixed
- Fixed network callbacks updating the UI and the map off the main thread.
- Fixed crashes from unknown location authorization status, missing routes and out-of-range route indexes.
- Fixed a retain cycle that kept the map view, the route detail controller and route info alive.
- Fixed toll cost estimation completing before the results arrived on iOS 14 and below.
- Fixed stale route and route summary responses overwriting newer results.
- Fixed via points supplied as a Mappls Pin being plotted at the origin.
- Fixed Mappls Pin lookups never calling back when no coordinates were returned, so waypoint markers were missing.
- Fixed a failed Mappls Pin lookup hiding every waypoint marker, including those that already had coordinates.
- Fixed the same Mappls Pin used at more than one waypoint position resolving only for the first.
- Fixed route report summaries being dropped when one report had no icon.
- Fixed in-flight route summary requests not being cancelled.
- Fixed the default map bounds having its south-west and north-east corners swapped.

##### Removed
- Removed the unused CocoaPods podspec; the SDK is distributed with Swift Package Manager.
- Removed unused duplicate cell classes and dead congestion-delay code.

### MapplsFeedbackKit

#### 3.0.2 (15 Oct, 2026)

- Minimum supported iOS version is lowered to 13.0.

#### 3.0.1 (15 Oct, 2026)

- SDK is now distributed as an XCFramework through Swift Package Manager.
- Minimum supported iOS version is now 15.0.
- Updated `MapplsAPICore` dependency to `2.1.5`.
- CocoaPods distribution is discontinued.

#### 3.0.0 (09 Feb, 2025)

- Authentication and authorization mechanisms have been revised.

#### 2.0.0 (16 Nov, 2024)

- `bitcode` is disabled to support Xcode 16.
- URL property for icon is set in responnse of Report Categories master to use in UI.

### MapplsGeoanalytics

#### 2.0.2 (08 Oct, 2026)

##### Changed

- Updated dependencies: MapplsAPICore 2.1.6, MapplsAPIKit 3.0.10 and MapplsMap 7.0.1.

## 2.0.1

##### Changed

- Updated minimum iOS deployment target to 13.0.
- Revised authentication and authorization mechanisms (auth2).
- Added Swift Package Manager (SPM) distribution via a binary XCFramework.

### MapplsGeofenceUI

#### 2.0.1 (14 Dec, 2026)

##### Added
- Method provisioning check using `MapplsAuthAdapter` from MapplsAPICore. If the geofence plugin is not provisioned for the credentials in use, property setters and shape methods log "Method Not Provisioned" and do nothing.

##### Changed
- Updated dependencies to MapplsAPICore 2.1.6, MapplsAPIKit 3.0.10 and MapplsMap 7.0.1.
- Swift Package Manager dependency URLs moved to the `mappls-api` GitHub organization (`mappls-api-core-ios-distribution`, `mappls-api-kit-ios-distribution`, `mappls-map-ios-distribution`).
- `MapplsGeofenceViewDelegate.shouldEnableDragging(controlPoint:)` no longer has a default implementation. Classes conforming to the delegate must implement it (return `nil` to keep the previous behavior).
- Sample app moved to `sample/`, and hardcoded keys were removed from it. Set your own keys in `AppDelegate.swift` before running it.

#### 1.0.7 (21 Oct, 2026)

##### Changed
- Updated to the latest dependencies.

#### 1.0.4 (08 Oct, 2026)

##### Changed
- Updated to the latest dependencies.

#### 1.0.3 (24 Dec, 2026)

##### Changed
- Added a delegate method to stop dragging.

#### 1.0.2 (25 Feb, 2022)

##### Changed
- 'bitcode' disabled to support Xcode 15. |

### MapplsNearbyUI

#### 2.0.3 (10 Dec, 2026)

##### Changed
- Updated dependency `MapplsMap` to `7.0.1`.
- Updated dependency `MapplsUIWidgets` to `2.0.3`.

#### 2.0.2 (07 Oct, 2026)

##### Changed
- Now distributed as a Swift Package via the Mappls iOS distribution repository.
- Updated Mappls SDK dependencies.

#### 1.0.2 (25 Feb, 2025)

##### Changed
- 'bitcode' disabled to support Xcode 15.

### MapplsUIWidgets

#### 2.0.3 (15 Oct, 2026)

##### Changed
- Updated dependencies: `MapplsAPICore` 2.1.6, `MapplsAPIKit` 3.0.10 and `MapplsMap` 7.0.1.
- The `MapplsAPIKit` dependency now resolves to any compatible 3.x release (3.0.9 or later) instead of an exact version.
- The minimum iOS deployment target of the SDK remains 13.0.

#### 2.0.2 (15 Oct, 2026)

##### Added
- Added a global property `gloabl` (`Bool`, default `false`) in `MapplsAutocompleteFilter` to control the `global` option sent with autosuggest requests.

##### Changed
- Re-structured the project and consolidated the example app into the `SearchExample` target.
- Improved memory management across autocomplete and place picker components (added `deinit` cleanup and `[weak self]` usage to avoid retain cycles).

#### 2.0.1 (01 Apr, 2026)

##### Added
- Added a delegate method to set request options for auto-suggest.

##### Removed
- Removed the `zoom` and `hyperLocal` parameters.

#### 2.0.0 (06 Jun, 2025)

##### Changed
- Updated minimum iOS deployment target to 13.0.
- Revised authentication and authorization mechanisms (Auth 2.0 support).
- Added method ID restriction.

### RasterCatalouge

#### 1.0.2 (16 Dec, 2026)

##### Changed

- Updated dependencies:
  - `MapplsAPICore` to `2.1.6`
  - `MapplsAPIKit` to `3.0.10`
  - `MapplsMap` to `7.0.1`
- `MapplsMap` is now resolved from the `mappls-map-ios-distribution` repository instead of `mappls-map-ios-distribution-base`.

##### Removed

- CocoaPods distribution (podspec and publishing pipeline). The SDK is distributed through Swift Package Manager.

#### 1.0.1 (09 Oct, 2026)

##### Added

- Support for Mappls Authorization 2.0 (OAuth based authentication).

##### Changed

- Re-structured the project and added Swift Package Manager (SPM) support.
- Updated dependencies:
  - `MapplsAPICore` to `2.1.4`
  - `MapplsAPIKit` to `3.0.8`
  - `MapplsMap` to `6.1.5`

#### 0.1.0 (15 Jul, 2022)

##### Changed

- Initial Mappls release.
