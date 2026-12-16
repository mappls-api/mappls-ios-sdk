# Changes to the MapplsDirectionUI SDK for iOS
## 2.0.1 - 10 Dec, 2026

### Added
- Added `resetDirectionsUI()` in `MapplsDirectionViewController`.
- Added `mapplsPinModuleAccessKey` in `MapplsDirectionUIConfiguration` to resolve waypoints supplied as a Mappls Pin.
- Added `lmsAuthKey` in `MapplsDirectionUIConfiguration` to override the analytics auth key.
- Added a privacy manifest (`PrivacyInfo.xcprivacy`) declaring location collection and `UserDefaults` access.
- Added accessibility labels for the map control buttons.

### Changed
- `restDirectionsUI()` is deprecated, use `resetDirectionsUI()` instead.
- The request URL is no longer logged in release builds.
- Base URL settings are now validated and ignored unless they are absolute URLs with a scheme.
- Minimum deployment target is now declared consistently as iOS 13.0.

### Fixed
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

### Removed
- Removed the unused CocoaPods podspec; the SDK is distributed with Swift Package Manager.
- Removed unused duplicate cell classes and dead congestion-delay code.

## 1.0.10 - 06 Feb, 2025

### Added
- Added a function to rest Mappls Direction Controller.
- Added `controller` parameter in `didRequestForGoBack` delegate function.
- Improvemtns

## 1.0.9 - 17 Dec, 2024

### Added
- Added support for letest Mappls SDKs.
- Added provision to change the base url of routing and search apis.
- direction list ui enchancement
- added support for manuever image

## 1.0.8 - 27 Dec, 2023

### Added
- Added dotted polyline for walking profile.

### Fixed
- Bug fixes.

## 1.0.8 - 27 Dec, 2023

### Added
- Added dotted polyline for walking profile.

### Fixed
- Bug fixes.

## 1.0.7 - 11 Oct, 2023

### Added
- Added support for `Light`, `Dark` and `Auto` theme 
- Fixed a crash on route preview.



## 1.0.6 - 24 Aug, 2023

### Added
- Added callbacks 'removeViaPointButtonClicked' which called on click of clear button.
- Added callback function 'expandView' which called on expanding collapsed view in case of via points.

### Fixed 
- Fixed an issue where on click of button of "View on Map", It was calling function multiple times.
- On removing via point route is refreshed.
- Delegate function 'addViaPointButtonClicked' is called on click of '+' button.

## 1.0.5 - 02 Aug, 2023

### Added
- Added a drivingMode selector view  
- added support for landscape mode
- added `MapplsDirectionUIConfiguration` class to configure `DirectionViewController`.

### Fixed 
- Route first step is added in direction list.
 

## 1.0.4 - 03 May, 2023
### Added
- Added a retry UI on direction screen 
- Added a delegate to provide option for route request


## 1.0.3 - 03 May, 2023
### Added
- Added a retry UI on direction screen 
- Added a delegate to provide option for route request

### Fixed

- Fixed UI on preview screen.


## 1.0.2 - 17 April, 2023

### Changed

- added a parameter `viewController` of type `UIViewController` in a delegate function (didRequestForStartNavigation) of `MapplsDirectionViewController`

### Added:

- Added a overlay screen while requesting for route
- Some UI Enchancment
- Introduced a property `shouldShowTollCostEstimation` to show toll information its default value is `false`
- Introduced a property `shouldShowRouteReportSummary` to show routeReportSummary information, its default value is `false`
- Introduced a property `isShowCongestionDelayOnRoute` to show congestion delay information on route, its default value is `false`

### Fixed
- Bug fixes and improvements.

## 1.0.1 - 22 Jun, 2022

### Changed

- Added Objective c support. and Added directionListDefault button.

## 1.0.0 - 14 Jun, 2022

### Changed

- Initial release as per Mappls branding.
  
