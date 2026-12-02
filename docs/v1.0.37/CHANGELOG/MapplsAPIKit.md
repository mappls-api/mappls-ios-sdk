# Changes to the MapplsAPIKit SDK for iOS

## 2.0.40 - 2 Dec, 2026

### Fixed
- **Crash when parsing directions responses with missing or malformed lane data.** `Intersection` and `Lane` no longer force-cast or force-unwrap the lane `valid` and `indications` fields. A lane with a missing `valid` flag is treated as not usable, and a lane with missing, empty or unrecognized `indications` now has an empty `LaneIndication` instead of crashing.
- `Intersection.usableApproachLanes` is now built from the parsed lanes in a single step instead of by incremental mutation. Its value is unchanged for valid responses.

## 2.0.39 - 19 Oct, 2026

### Added
- **Language support for routing (`RouteOptions.lang`).** Added a new optional `lang` (`String?`) request parameter to `RouteOptions`. When set, it is sent as the `lang` query parameter so turn-by-turn and visual routing instructions can be returned in the requested language. When left `nil`, the parameter is omitted and the server default is used.

### Changed
- **`MapplsPOIAlongTheRouteOptions.responseLanguage` is now a `String?` (breaking).** The property changed from `Bool` to `String?`. Previously it was a flag that sent an empty `responseLang` query value; it now sends the language code you provide (for example `"hi"` or `"en"`). When `nil`, the `responseLang` parameter is omitted entirely.
  - Migration: replace `options.responseLanguage = true` with a language code, e.g. `options.responseLanguage = "hi"`, and remove any `options.responseLanguage = false` assignments (the default `nil` already skips the parameter).
- **Boolean flags on `RouteOptions` are now non-optional and Objective-C visible (breaking).** `instructions`, `skipWaypoints`, `tollPass`, and `eType` changed from optional `Bool?` to non-optional `@objc Bool` defaulting to `false`. Each flag is now included in the request only when set to `true`, and all four are accessible from Objective-C.
  - Migration: Swift callers that assigned `nil` should now rely on the `false` default; callers that read these as optionals should treat them as plain `Bool`.
- Removed the always-on `language` query parameter from the base `DirectionsOptions` request so routing language is controlled explicitly via `RouteOptions.lang` instead of being derived from the device locale on every request.

## 2.0.38 - 25 Sep, 2026
### Added
- Added a `responseLanguage` option to `MapplsNearbyAtlasOptions`, `MapplsTextSearchAtlasOptions`, and `MapplsPOIAlongTheRouteOptions` to request the response in a specified language.
- Added a `lang` property to the AutoSuggest (`MapplsAutoSuggestLocationResults`) and Nearby (`NearbyResult`) responses indicating the language of the returned results.
- Added an `isKeyword` property to `MapplsPlaceExplanation`.
### Changed
- Renamed the `searchType` request parameter to `global` in `MapplsAutoSearchAtlasOptions`, `MapplsNearbyAtlasOptions`, `MapplsAtlasGeocodeOptions`, and `MapplsReverseGeocodeOptions`.
### Removed
- Removed the unused internal `AutoSuggestResult` struct.

## 2.0.32 - 25 Jul, 2025

### Added

- Added a `richInfo` object in poi along the route repsonse .

### Fixed

- Resolved an issue with EntryCoordinates in the reverse geocode API response.


## 2.0.31 - 10 Apr, 2025

### Fixed

- Improved DIGIPIN logic.
- Fixed error hadling in reverse geocode.

## 2.0.30 - 03 Feb, 2025

### Added
- Added Smart trip api.
- Added a `MapplsDigiPinUtility` class to get digipin from coordinate and vice-versa. 
- Added a page info, partner flag and filters in poi along the route.
- Added `EntryCoordinates` in response of reverse geocode api.

## 2.0.29 - 17 Dec, 2024

### Added
- Introduced the `maneuverId` property in the `VisualInstruction` class.
- Added a function `getShortInstructionAndManeuverId` to retrieve `maneuverId` and `shortInstructions` in the MapplsDirectionsUtility class.
- Added a provision to cancel directions requests.
- Optimizations.

## 2.0.28 - 20 Nov, 2024

### Changed
- An issue is fixed where a crash was happening on getting the route while the language `Telugu` was selected.
- Spoken instruction for arrival of destination or via point is set for different languages.

## 2.0.27 - 13 Nov, 2024

### Changed
- Code to get route is improved to prevent error prone results.

### Added
- Added multi language support to speak and visualize routing instructions by setting language name in MapplsAccountManager of library MapplsAPICore.
- Added multi language support to speak toll, events and custom spoken instructions.
- In response object of wrapper of API of Route, object for infomation of tollable road strech is added.
- In request class RouteOptions to get Route, new properties 'catCode', 'remainingSoc', 'expectedSoc' and 'expectedSocDuration' are added to consider as response.
- In response object of wrapper of API of Nearby, new objects 'partnersFlag' and 'baseUrl' added.
- In response object of wrapper of API of Autosuggest, new objects 'partnersFlag' and 'baseUrl' added.
- In request object of wrapper of API of Autosuggest properties 'isRichData' and 'shouldExplain' are added.
- New function 'getAutoSuggestionCompleteResult' is added in AutosuggestManager where response type contains explanation object and location results etc.

## 2.0.26 - 23 Oct, 2024

### Added
- Bitcode disabled to support Xcode 16.

## 2.0.25 - 10 Oct, 2024

### Added
- Added wrapper for Smart Trip Planning API.

## 2.0.24 - 23 Jul, 2024

### Changed
- Issue fixed for support of MapplsAnnodationExtension library.

## 2.0.23 - 03 Jul, 2024

### Added
- Added New Maneuver IDs with function to get them. Older function to get Maneuver Id is renamed by post fixing word legacy.
- Fixed rounding off logic of unit for metric system.
- Function of `getCongestionDelays` is modified to get more info related to congestion like delayDuration, delayDistance, midCoordinate etc.

## 2.0.22 - 08 May, 2024

### Added
- Apple Privacy Manifest file added.
- New paramters introuduced in response of Goecode and ReverseGeocode.
- Some paramters in request class of Driving Range MapplsDrvingRangeOptions are made optional.

## 2.0.21 - 31 Jan, 2024

### Added
- Security Improvements.

## 2.0.20 - 27 Oct, 2023

### Changed
- Security Improvements.

## 2.0.19 - 22 Sep, 2023

### Changed
- Bug fixes & Improvements.

## 2.0.18 - 22 Aug, 2023

### Changed
- Bug fixes & Improvements.

## 2.0.17 - 01 Aug, 2023

### Changed
- Improvements in Short Instructions.

### Fixed
-  Crash fixed if distance property is not found in route api response.

## 2.0.16 - 27 Jun, 2023

### Added
- Driving Range API wrapper is added.

### Changed
- In routing api correct the value of direction profile for trucking.
- Some improvements.

## 2.0.15 - 07 Jun, 2023

### Changed
- Bug fixes & Improvements.

## 2.0.14 - 30 May, 2023

### Changed
- Domain of APIs changed.
- In APIs of Distance Matrix and Reverse Geocode authentication process is changed.

### Fixed
- Bug Fixes.

## 2.0.13 - 2 May, 2023

### Added
- Added `responseLanguage` request parameter in AtlasOptions class.
- Added `path` parameter in the direction init meathod.
- Added `instructions` in request paramter of direction api.
- Added `language` in request paramter of reverseGocode api.

### Fixed
- Fixed mappls length formator.

## 2.0.12 - 9 Feb, 2023

### Added
- Added Fuel Cost api in MapplsAPIKit.

### Fixed
- Fixed an issue in api call for costEstimation.

## 2.0.11 - 9 Feb, 2023

### Fixed
- Fixed an issue in api call for costEstimation.

## 2.0.10 - 30 Jan, 2023

### Changed
- Error code opimization for initializing Map.

## 2.0.9 - 02 Jan, 2023

### Added
- API wrapper added to get cost of tolls etc which can be consumed by Manager class `MapplsCostEstimationManager` and request class `MapplsCostEstimationOptions`.

## 2.0.8 - 09 Dec, 2022

### Fixed
- Issue of incorrect `Lanes` is fixed.
- A bug of ETA refresh is fixed where driving profile was not dynamic based on route requested.
- Turf code is refactored.

## 2.0.7 - 21 Oct, 2022

### Added
- Turf library related claasses are added.
- To get congestion delays for a route, a helper function `getCongestionDelays` added in class of MapplsDirectionUtility.

### Fixed
- For some of API managers host was not setting correctly on passing programmatically.

## 2.0.6 - 13 Oct, 2022

### Added
- A new property `richInfoDictionary` is added in response class of place detail request.
- As a new enum `MapplsRawInfoType` is added in Core SDK, A function `getRawInfo` is added in response class of place detail request to get specific dictionary object based on type.

### Changed
- Timeout interval is reduced for some of APIs to improve performance.

## 2.0.5 - 05 sept, 2022

### Added

- Introduced MapplsWeatherAPI. 


## 2.0.4 - 06 sept, 2022

### Added

- added a userActivity and media in respnse of placeDetails apis.

## 2.0.3 - 24 Aug, 2022

### Added

- added a parameter to set host and scheme in init method of manager class.

## 2.0.2 - 22 Aug, 2022

### Added

- In response of Reverse Geocode `areaCode` is added.

### Fixed

- Fixed a crash while using sharedInstance of `MapplsDirection` class.

## 2.0.1 - 05 Jul, 2022

### Added

- In response of Reverse Geocode `Mappls Pin` is added.

## 2.0.0 - 11 Jun, 2022

Initial version of `MapplsAPIKit`.

**Changes Since last version released:**

### Merged

- Direction/Route API sdk is merged into this and upcoming updates no longer will be avaialable separately.
- Dependency of `MapplsAPICore` is added.
