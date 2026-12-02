# Inventory Report Templates

Fill these in during the workflow and write them to the report files (SKILL.md step 7). Every row has a repo-relative `file:line`. SDK facts follow SKILL.md rule 2.

## Summary

```markdown
## Mapbox usage inventory — <app / target>

Scope: <targets, configurations>. Tests: included | excluded
Versions resolved from: <Package.resolved path | Podfile.lock | Cartfile.resolved> | not resolved (declared only)
SDK sources: <where read, per package> | not available
Searched: <paths>. Skipped: <Pods/, DerivedData/, .build/, generated code, ...>

### Versions

| Package / pod           | Product                     | Declared        | Resolved | Linked by       | Notes                                        |
| ----------------------- | --------------------------- | --------------- | -------- | --------------- | -------------------------------------------- |
| `mapbox-maps-ios`       | `MapboxMaps`                | `from: 11.13.0` | 11.x.y   | `App`, `Widget` | Swift Package Manager                        |
| `mapbox-navigation-ios` | `MapboxNavigationCore`      | `exact: 3.x.y`  | 3.x.y    | `App`           |                                              |
| `MapboxNavigation`      | `MapboxNavigation` (v2)     | `pod '~> 2.20'` | 2.x.y    | `LegacyNav`     | CocoaPods (trunk read-only since 2026-12-02) |
| `mapbox-navigation-ios` | `MapboxCoreNavigation` (v2) | `~> 2.17`       | 2.x.y    | `TripKit`       | Carthage (`Cartfile.resolved`)               |

Toolchain: Swift tools x, SWIFT_VERSION x, deployment targets <per target>, Xcode x (if recorded)

### Packages and targets

| Product | Targets that link it | Imports in code | Notes |
| ------- | -------------------- | --------------- | ----- |
```

## Usage table

One row per symbol and overload. Count call sites. `Call-site types` is what the app code passes, with argument labels. `SDK signature` comes from the SDK sources, or is `unresolved`.

```markdown
| Area    | Type                       | Member               | Call-site types / constant   | SDK signature                                            | Call sites | Where (file:line)                               | Context     | Flags |
| ------- | -------------------------- | -------------------- | ---------------------------- | -------------------------------------------------------- | ---------- | ----------------------------------------------- | ----------- | ----- |
| Camera  | `MapboxMap`                | `setCamera(to:)`     | `(CameraOptions)`            | `unresolved`                                             | 3          | `App/Map/MapViewController.swift:88`, `...:140` | user action |       |
| Routing | `NavigationRouteOptions`   | `init(coordinates:)` | `([CLLocationCoordinate2D])` | `sdk`: `init(coordinates:profileIdentifier:queryItems:)` | 1          | `App/Routing/RouteRequester.swift:42`           | per request |       |
| Setup   | `MapboxNavigationProvider` | `init(coreConfig:)`  | `(CoreConfig)`               | `unresolved`                                             | 1          | `App/AppDelegate.swift:31`                      | startup     |       |
```

`Flags`: `spi` (give the group, for example `@_spi(Experimental)` or `@_spi(Restricted)` in Maps, `@_spi(ExperimentalMapboxAPI)` or `@_spi(MapboxInternal)` in Navigation), `experimental`, `internal` (a `_Private` module or an internal SPI group), `deprecated` (`@available(*, deprecated)`), `wrapped` (called through an app wrapper). Leave empty when none.

## Parameters table

One row per call that takes configuration, per call site.

```markdown
| Call                        | Call site (file:line)         | Parameter                                | Value                                | Kind        | Value source               |
| --------------------------- | ----------------------------- | ---------------------------------------- | ------------------------------------ | ----------- | -------------------------- |
| `NavigationRouteOptions(…)` | `.../RouteRequester.swift:36` | `coordinates`                            | user location + `destination`        | dynamic     | `DestinationStore`         |
| `NavigationRouteOptions(…)` | `.../RouteRequester.swift:36` | `roadClassesToAvoid`                     | `[.toll]`                            | constant    | `RouteRequester.swift:12`  |
| `NavigationRouteOptions(…)` | `.../RouteRequester.swift:36` | `includesAlternativeRoutes`              | `false`                              | literal     |                            |
| `NavigationRouteOptions(…)` | `.../RouteRequester.swift:36` | set by the `NavigationRouteOptions` init | <each value it sets> or `unresolved` | sdk-default | SDK sources, version x.y.z |
```

A secret literal has the value `<redacted: kind>`. `Kind`: `literal`, `constant` (named constant, give its value), `dynamic` (give where it comes from), `sdk-default` (set inside an SDK initializer or call, read from the SDK sources).

## What to capture per area

- **Route request:** every option set on `RouteOptions`, `NavigationRouteOptions` or `NavigationMatchOptions` and the values the initializer sets (profile, waypoints and their options, alternatives, steps, attribute options, road classes to avoid, locale and units, voice and banner instructions, shape format and resolution, refresh, departure or arrival time, any option not on this list), the provider called (`routingProvider()`, `Directions`), and the type or function that receives the result (SKILL.md rule 8)
- **Navigation setup:** `CoreConfig` fields (v3) or `NavigationService` and `NavigationOptions` (v2), location source and simulation, routing and reroute configuration, history recording, telemetry and event settings, TTS configuration
- **Navigation session and observers:** each subscription or delegate (route progress, location matching, rerouting, arrivals, alternatives, banner and voice instructions, NotificationCenter observers in v2), and where it is cancelled or removed
- **Map:** `MapInitOptions` fields, style URI or JSON, `MapOptions` (constrain mode, glyph rasterization, size), gesture options, ornament options, debug options
- **Camera:** `CameraOptions` fields, animation options and durations, `viewport` states and transitions, `NavigationCamera` and `ViewportOptions`, padding
- **Style:** sources, layers and expressions added at runtime, with their ids and types, and style imports and configuration
- **Annotations and interactions:** annotation managers and their options, tap handlers, interactions, queried features and layer filters
- **Location:** puck type and its configuration, location provider and its options, permission requests
- **UI components:** each Mapbox view or view controller (`NavigationViewController`, `NavigationMapView`, top and bottom banners), its options, and the styles applied
- **CarPlay:** `CarPlayManager` setup, delegate methods implemented, templates used
- **Offline:** `TileStore` and `OfflineManager` options, tile regions, style packs, download and eviction settings
- **Other APIs:** direct HTTP calls to Mapbox endpoints (URL path, query parameters, which token type)
- **Text-to-speech:** voice settings, how speech events and speech synthesizers are managed and observed, custom synthesizers built on the SDK (`SpeechSynthesizing`), language and locale settings
- **Electronic Horizon and ADAS (v3):** `ElectronicHorizonConfig`, `RoadGraph.Edge.ADASAttributes`, road graph and road object usage, including custom and OpenLR objects, and observing Electronic Horizon events (`EHorizonEvent`, `EHorizonStatus`)

## Non-code configuration

```markdown
| Kind        | Where                        | What                                                |
| ----------- | ---------------------------- | --------------------------------------------------- |
| Token       | `App/Info.plist:24`          | `MBXAccessToken`, type `pk.`                        |
| Style       | `MapViewController.swift:50` | `mapbox://styles/<owner>/<id>`                      |
| Info.plist  | `App/Info.plist:30`          | `UIBackgroundModes`: `location`, `audio`            |
| Entitlement | `App/App.entitlements:8`     | `com.apple.developer.carplay-maps`                  |
| Storyboard  | `Main.storyboard:42`         | `MapView` custom class, `customModule="MapboxMaps"` |
```

Never print a token value or any other secret (SKILL.md rule 3). A secret passed as a literal is `<redacted: kind>` in the parameters table and in the JSON.

## JSON record

Write one JSON file next to the report so two runs can be compared. Paths are repo-relative. Parameters belong to the call site, not the symbol. Sort `versions` by package and product, `usage` by area, type, member and call-site types, and `calls` by file and line.

```json
{
  "app": "<name>",
  "scope": {
    "targets": ["App"],
    "configurations": ["Release"],
    "tests": false
  },
  "versions": [
    {
      "package": "mapbox-maps-ios",
      "product": "MapboxMaps",
      "declared": "from: 11.13.0",
      "resolved": "11.13.0",
      "targets": ["App"],
      "source": "App.xcodeproj/project.xcworkspace/xcshareddata/swiftpm/Package.resolved"
    }
  ],
  "usage": [
    {
      "area": "Routing",
      "type": "NavigationRouteOptions",
      "member": "includesAlternativeRoutes",
      "callSiteTypes": "(Bool)",
      "sdkSignature": "unresolved",
      "flags": [],
      "calls": [
        {
          "file": "App/Routing/RouteRequester.swift",
          "line": 42,
          "context": "per request",
          "wrappedBy": null,
          "parameters": [
            {
              "name": "includesAlternativeRoutes",
              "value": "false",
              "kind": "literal",
              "source": null
            }
          ]
        }
      ]
    }
  ],
  "config": [
    {
      "kind": "token",
      "where": "App/Info.plist:24",
      "what": "MBXAccessToken, type pk."
    }
  ],
  "notSearched": ["Pods/", "DerivedData/", "generated sources"]
}
```
