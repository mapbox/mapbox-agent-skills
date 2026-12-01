---
name: mapbox-ios-sdk-inventory
description: Produce a factual inventory of what an iOS app currently uses from the Mapbox SDKs, with a coding agent. Reports the declared and resolved version of every Mapbox package (Swift Package Manager, CocoaPods, Carthage or binary frameworks), the targets that use them, every Mapbox type, method, initializer and constant the code calls with file and line, the parameters passed (for example every route request option), and the non-code configuration (style, Info.plist, storyboards, offline, tokens by location only). Answers what is used and with which values. Read-only, version-agnostic, no recommendations. Use to answer "what do we use from Mapbox?", for support questions that depend on the exact parameters an app passes, or to compare two runs (for example before and after a migration). Migration planning and effort estimates come from the migration skills, not this one.
---

# Mapbox iOS SDK Usage Inventory

Reports what an iOS app uses from the Mapbox SDKs today. It describes. It doesn't judge, recommend or change anything. The agent searches the app's project and package files, code, storyboards, plists and resources. For SDK signatures, attributes and defaults it reads the sources of the exact resolved SDK version when they are available (rule 2).

**Reference files:**

- `references/report-template.md`: the report templates, the JSON record format, and the parameters to capture per API area

Read it before step 1.

## When to use

- "What do we use from Mapbox?", "which SDK versions and packages?", "which route request options do we pass?"
- Support conversations where the exact usage and values matter, for example which request parameters an app sends
- Comparing two runs, for example before and after a migration, by diffing `inventory.json`
- Before a migration, to hand the result to a migration skill

**Not covered:**

- Android (use `mapbox-android-sdk-inventory`), Flutter, React Native and web apps
- Judging usage (deprecated or inefficient APIs, antipatterns). If an audit skill is installed (`mapbox-ios-maps-audit`, `mapbox-ios-navigation-audit`), use it for an app already on Maps v11 / Navigation v3.
- Planning a migration, estimating its effort, or doing it. Use `mapbox-ios-maps-v10-to-v11-migration` or `mapbox-ios-navigation-v2-to-v3-migration`, and give them this inventory.
- Token security review (use `mapbox-token-security`), billing or pricing analysis

## Rules

1. **Read-only, except the report.** Don't edit, build or commit anything in the project. Reading lockfiles and project files is enough for versions. Don't run commands that resolve or update packages (`xcodebuild -resolvePackageDependencies`, `swift package resolve` or `update`, `pod install` or `update`): they can rewrite `Package.resolved` or `Podfile.lock`. Don't read files outside the repository, such as `~/.netrc`. The report files are the only files written (step 7).
2. **Evidence for every entry.** Each row has a repo-relative `file:line` in the app. Facts about the SDK itself (a signature, an attribute, a default value) come only from the sources or API reference of the exact resolved version: the package checkout (for example `SourcePackages/checkouts/` in DerivedData, or `Pods/`), or the public source repository and docs at that version tag. Some Mapbox modules ship only as binary frameworks (for example `MapboxCoreMaps`, `MapboxCommon`, `MapboxNavigationNative`): use their `.swiftinterface` or headers, or write `unresolved`. Label SDK facts `sdk` with the version. Never fill them in from memory.
3. **Never print secrets.** This covers every secret and credential, not only Mapbox tokens: access tokens, API keys, passwords, signing and provisioning settings, download credentials, authorization headers and keys inside URLs. Record where each is set (file, key name, and for a Mapbox token its type `pk.`, `sk.` or other) and never the value. A literal passed to a call that is or looks like a secret is written as `<redacted>` with its kind, for example `<redacted: Mapbox public token>`. When in doubt, redact.
4. **Mark what you can't resolve.** A parameter that comes from a variable, remote config, a server, a build setting or another target is `dynamic`, with the place it comes from. Never guess a value.
5. **Declared and resolved versions.** The requirement in the project or manifest (`from:`, `exact:`, a range, a branch or revision, a Podfile constraint) and the version actually resolved can differ. Report both. Resolved versions come from `Package.resolved`, `Podfile.lock` or `Cartfile.resolved`. Name the file used. If there is no lockfile, report declared requirements only and say so.
6. **No judgment.** Don't call anything wrong or slow, and don't recommend changes. The `deprecated`, `experimental`, `spi` and `internal` flags are allowed as facts (step 4). Fixes and recommendations belong to other skills. Naming a next step at the end of the summary is allowed (step 7).
7. **Count honestly.** Report call sites (each call), not files. State what was searched and what was skipped (`Pods/`, `DerivedData/`, `.build/`, generated code, tests unless asked).
8. **Mapbox usage only, no source excerpts.** Quote no app code beyond the Mapbox call expression itself. Don't describe what the app's own logic does, how it decides things, or code that doesn't touch Mapbox. When a value comes from app code or a result goes into it, name the type or function and stop there.

## Workflow

### 1. Scope

Find the Xcode projects, workspaces and local Swift packages, then the targets: the app, its extensions (widgets, notification, CarPlay scene, App Clip), frameworks and local packages. List the build configurations and schemes. Ask which targets to cover only when the repo has several apps. A monorepo with several apps gets one inventory per app. Say whether tests are included (default: no).

### 2. Build and versions

From the project files, package manifests and lockfiles:

- Every Mapbox package or pod: declared requirement, resolved version, the target that links it, and the products used. Mapbox packages include `mapbox-maps-ios` (`MapboxMaps`), `mapbox-navigation-ios` (`MapboxNavigationCore`, `MapboxNavigationUIKit`, `MapboxDirections` in v3; `MapboxCoreNavigation`, `MapboxNavigation` in v2, which also shipped through CocoaPods and Carthage), `mapbox-directions-swift`, `mapbox-search-ios`, `mapbox-common-ios`, `mapbox-core-maps-ios`, `mapbox-navigation-native-ios` and `turf-swift`. Look in `project.pbxproj` (`XCRemoteSwiftPackageReference` requirements and the products each target links), `Package.swift`, `Package.resolved` (in the workspace or `.xcodeproj/project.xcworkspace/xcshareddata/swiftpm/`), `Podfile` and `Podfile.lock`, `Cartfile` and `Cartfile.resolved`, and vendored `.xcframework` binaries.
- If any Mapbox dependency comes from CocoaPods, record it as usual, and add this fact to its Notes: CocoaPods trunk became read-only on December 2, 2026. It accepts no new podspecs, so later Mapbox SDK releases aren't published there. Versions already published still install. Write it as a fact in the report, not a warning. In the summary, name the move to Swift Package Manager as a possible next step (step 7).
- Where download credentials or tokens are configured (for example a Podfile or build script that references `.netrc`), by location only
- Toolchain: Swift tools version, `SWIFT_VERSION`, deployment targets per target, and the Xcode version when the project records it
- Other libraries that wrap or depend on Mapbox (CarPlay helpers, third-party wrappers)

### 3. Packages and targets

List each Mapbox product in use and the targets that link it. Then check which are linked but unused (no `import` in that target's code) and which are used without being linked directly. A product that a linked Mapbox package depends on is reachable: for example `MapboxNavigationCore` depends on `MapboxMaps` and `MapboxDirections`, which depends on `Turf`. Read the dependency's `Package.swift` or podspec at the resolved version to tell them apart. If you can't read it, list the product as transitive and say that it wasn't checked.

### 4. Usage

Find every use of a Mapbox symbol in Swift and Objective-C. Imports are only the starting point:

- `import` of Mapbox modules, including `@_spi(...) import`, `@testable import` and `_Private` modules, and Objective-C `@import` and `#import`
- Then follow the types. Swift lets a file call members of a Mapbox type it reaches through another value without importing the module (unless the `MemberImportVisibility` feature is on), for example `holder.map.setCamera(to:)`. Follow every variable, property, parameter and return value that holds a Mapbox type, into the files that receive it.
- Storyboards and XIBs whose custom class is a Mapbox view (`customModule="MapboxMaps"`), and SwiftUI views from Mapbox (`Map`, `MapReader`, map content)

For each symbol, record the type, the method, property or initializer, the overload (argument labels) and each constant or enum case, with `file:line`. Record the argument types and labels as written at the call site. The declared SDK signature comes from SDK sources (rule 2), or is `unresolved`. Include:

- Extensions, result builders and protocol conformances (delegates and observers the app implements, such as `NavigationViewControllerDelegate`)
- Calls made through the app's own wrappers (record the wrapper and its callers)
- Flags: `spi` with the group for symbols reached through `@_spi(...) import` (for example `Experimental` and `Restricted` in Maps, `ExperimentalMapboxAPI` and `MapboxInternal` in Navigation), `experimental` from an experimental SPI group or a documented experimental annotation, `internal` for `_Private` modules or internal SPI groups, and `deprecated` from `@available(*, deprecated...)`. Take them from the import or the SDK sources, and record the exact group or attribute, because other Mapbox SDKs have their own.
- The lifecycle context of the call: once at startup, per location update, per frame, per user action. Say when it can't be told.

Group rows by area (setup, map, style, camera, annotations, gestures, location, routing, navigation session, observers, UI, CarPlay, voice, electronic horizon, offline, search, other). Use the record format in the reference.

### 5. Parameters

For calls that take configuration, record the values passed, not just that the call exists. The reference lists what to capture per area. For a route request, record every option set on the options object and where the waypoints come from. Mark each value `literal`, `constant` or `dynamic`.

Some SDK types set values the app code doesn't show. For example, the `NavigationRouteOptions` initializer sets options that a plain `RouteOptions` doesn't. Record the call, then list the values it sets from the SDK sources of the resolved version, marked `sdk-default`. If the sources aren't available, write `unresolved` and say that the request contains more than the app code shows.

### 6. Non-code configuration

Style URIs and style JSON (sources and layers if loaded from the app), Info.plist keys (`MBXAccessToken` by location only, location usage descriptions, `UIBackgroundModes`), entitlements (CarPlay), storyboard and XIB attributes on Mapbox views, `.xcconfig` values that feed SDK calls, offline regions and style packs, bundled style or GeoJSON files, direct HTTP calls to Mapbox APIs (Directions, Geocoding, Matrix, Tilequery and others) in the app code.

### 7. Report

Before writing, scan the whole report for secrets (rule 3): strings starting with `pk.`, `sk.` or `tk.`, JWT-like strings, long random-looking strings, `key=`, `token=`, `password=` and `Authorization` values, and URLs with credentials. Replace each with `<redacted>`. Also remove any code excerpt that rule 8 doesn't allow. Say in the summary how many values were redacted.

Write the report to files, because the full tables are too long for chat: `mapbox-inventory/inventory.md` and `mapbox-inventory/inventory.json` at the repository root, or a directory the developer names. Don't add them to git. Tell the developer where they are.

In chat, show only the summary:

- Versions, packages and targets
- Areas used, with call-site counts
- Values that stayed `dynamic` or `unresolved`
- What wasn't searched, and anything you couldn't confirm

The report contains file paths, type names and style identifiers from the app. It belongs to the developer. Say so, and that they should review it before sharing it with anyone, including Mapbox.

Offer the next step by name (a migration or audit skill, or the move from CocoaPods to Swift Package Manager when the app uses Mapbox pods), and don't start it.
