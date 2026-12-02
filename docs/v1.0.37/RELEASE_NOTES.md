# Mappls iOS SDK 1.0.37

Documentation: [`docs/v1.0.37/README.md`](docs/v1.0.37/README.md)

## Updated SDKs since v1.0.36

- **MapplsAPICore** 1.0.18 → 1.1.1
- **MapplsAPIKit** 2.0.39 → 2.0.40

## Changelog

### MapplsAPICore

#### 1.1.1 (02 Dec, 2026)

##### Changed
- Improvements.

#### 1.1.0 (25 Nov, 2026)

##### Fixed
- **Crash and lost callbacks when several API requests run at the same time.** The shared managers for SDK URL configuration, license, OAuth, OAuth refresh and public key now protect their pending-callback list and in-progress flag with a lock. Each queued caller is completed exactly once, and a request started from inside a completion handler is no longer dropped.
- **Duplicate completion when the cached SDK URL configuration has expired.** The request now waits for the refreshed configuration and completes once. Previously the caller received an "SDK configuration" error first and a second completion after the refresh finished.

##### Changed
- The shared managers' stored request task (for example `sessionDataTask`) is now `nil` once its request has finished, instead of holding the finished task.
- The `MapplsAPICoreTests` target now uses an iOS deployment target of 15.0 so it builds with current Xcode. The framework's deployment target is unchanged.

#### 1.0.19 (16 Oct, 2026)

##### Added
- Swift Package Manager distribution for the `MapplsAPICoreOnPremise` variant, published to its own distribution repository.

##### Changed
- Improvements and bug fixes.

#### 1.0.18 (23 Jul, 2026)

##### Added
- CocoaPods release support for both the general `MapplsAPICore` pod and the `MapplsAPICoreOnPremise` pod through the release pipeline.

##### Changed
- Improvements and bug fixes.

#### 1.0.17 (17 Jul, 2026)

##### Added
- Improvements and bug fixes.

#### 1.0.16 (02 Feb, 2025)

##### Added
- Improvements and bug fixes.

#### 1.0.15 (17 Dec, 2024)

##### Added
- Improvements

#### 1.0.14 (13 Nov, 2024)

##### Added
- Added provision to set language in account manager to speak and visualize routing instructions.

#### 1.0.13 (23 Oct, 2024)

##### Added
- Bitcode disabled to support Xcode 16.

#### 1.0.12 (10 Oct, 2024)

##### Added
- Support added for Smart Trip Planning API.

#### 1.0.11 (08 May, 2024)

##### Added
- Apple Privacy Manifest file added.
- Some support issue resolved for MapplsUIWidget SDK.

#### 1.0.10 (27 Oct, 2023)

##### Changed
- Security Improvements

#### 1.0.9 (22 Sep, 2023)

##### Changed
- Bug fixes & Improvements.

#### 1.0.8 (18 Aug, 2023)

##### Changed
- Bug fixes & Improvements.

#### 1.0.7 (07 Jun, 2023)

##### Changed
- Bug fixes & Improvements.

#### 1.0.6 (30 May, 2023)

##### Changed
- Domain of APIs changed.

##### Fixed
- Bug fixes.

#### 1.0.5 (30 Jan, 2023)

##### Changed
- Error code opimization for initializing Map.

#### 1.0.4 (09 Dec, 2022)

##### Changed
- A custom property `modelName` of extension `UIDevice` is made public.

#### 1.0.3 (13 Oct, 2022)

##### Changed
- Timeout interval is reduced for some of APIs to improve performance.
- A new enum `MapplsRawInfoType` is added.

#### 1.0.2 (23 Aug, 2022)

##### Fixed
- Fixed a crash while using `MapplsTokenAuthenticationAPISharedManager` in `MapplsLicenseInterceptor` class.

#### 1.0.1 (17 Aug, 2022)

##### Added
- Introduced a property `isEnableLogging` In MapplsAccountManager
- On the based of Who am i respose region is set in MapplsAccountManage.

#### 1.0.0 (10 June, 2022)

Initial version of `MapplsAPICore`.

### MapplsAPIKit

#### 2.0.40 (2 Dec, 2026)

##### Fixed
- **Crash when parsing directions responses with missing or malformed lane data.** `Intersection` and `Lane` no longer force-cast or force-unwrap the lane `valid` and `indications` fields. A lane with a missing `valid` flag is treated as not usable, and a lane with missing, empty or unrecognized `indications` now has an empty `LaneIndication` instead of crashing.
- `Intersection.usableApproachLanes` is now built from the parsed lanes in a single step instead of by incremental mutation. Its value is unchanged for valid responses.
