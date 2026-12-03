# Mapbox Agent Skills

**Comprehensive Agent Skills** that teach AI assistants how to build fast, beautiful, secure Mapbox applications across **Web, iOS, Android, and Flutter** platforms. Covers performance optimization, cartographic design, framework integration, platform migration, search integration, geospatial operations, navigation, and security best practices.

## Quick Start

### Codex Plugin Local Testing

This repository includes a Codex plugin manifest at `plugins/mapbox/.codex-plugin/plugin.json` and a repo marketplace at `.agents/plugins/marketplace.json`.

Codex marketplaces currently expect a plugin subdirectory such as `plugins/mapbox`. To avoid maintaining a second tracked copy of every skill, keep editing the root `skills/` directory and generate the local plugin package before testing:

```bash
npm run build:codex-plugin
codex plugin marketplace add .
codex plugin marketplace list
```

Then restart Codex and install the `mapbox` plugin from the `Mapbox Agent Skills` marketplace.

The generated `plugins/mapbox/skills/` and `plugins/mapbox/.mcp.json` files are ignored by git.

### Open Plugins (Cursor, Codex, GitHub Copilot, Claude Code)

This repository conforms to the [Open Plugins specification](https://open-plugins.com/), making it installable in any conformant tool - Cursor, Codex, GitHub Copilot, Claude Code, and more.

Add the marketplace source:

```
/plugin marketplace add mapbox/mapbox-agent-skills
```

Then install the plugin:

```
/plugin install mapbox
```

### Claude Plugin (Claude Code)

Install as a Claude Code plugin to get skills and MCP servers in one step:

```
/plugin marketplace add mapbox/mapbox-agent-skills
```

Then install the plugin:

```
/plugin install mapbox
```

This adds all Mapbox skills and connects the `mapbox`, `mapbox-devkit`, and `mapbox-docs` MCP servers automatically.

### Skills CLI

Install all Mapbox Agent Skills:

```bash
npx skills add mapbox/mapbox-agent-skills
```

Install specific skills:

```bash
npx skills add mapbox/mapbox-agent-skills --skill mapbox-web-performance-patterns
```

List available skills:

```bash
npx skills add mapbox/mapbox-agent-skills --list
```

> **💡 Pro tip:** These skills work great on their own, but they're even more powerful when combined with the [Mapbox MCP DevKit Server](https://github.com/mapbox/mcp-devkit-server). Skills provide the expertise (performance patterns, design principles), while MCP tools provide the actions (create styles, generate previews). Together, they enable complete workflows from design to deployment.

## What are Agent Skills?

Agent Skills are folders containing instructions and resources that AI assistants (like Claude Code, Cursor, GitHub Copilot) can discover and use to perform tasks more effectively. Unlike tools (which provide actions) or prompts (which provide workflows), skills provide **domain expertise** - the "know-how" that helps AI make informed decisions.

Think of skills as giving your AI assistant a specialized education in Mapbox development best practices.

## Available Skills

**Platform Coverage:**

- 🌐 **Web**: React, Vue, Svelte, Angular, Next.js (Mapbox GL JS)
- 📱 **iOS**: Swift, SwiftUI, UIKit (Maps SDK for iOS)
- 📱 **Android**: Kotlin, Jetpack Compose, View system (Maps SDK for Android)
- 📱 **Flutter**: Dart (Maps SDK for Flutter, iOS and Android)

---

### 🗺️ mapbox-geospatial-operations

**Expert guidance on choosing between offline geometric tools and routing APIs for geospatial operations.**

Helps AI assistants select the right tool based on problem type (geometric vs routing), accuracy requirements, and performance needs. Features the "as the crow flies" vs "as the crow drives" decision framework.

**Use when:**

- Deciding between offline calculations and API calls
- Calculating distances (straight-line vs road distance)
- Checking if points are within an area
- Creating travel-time zones vs distance buffers
- Optimizing geospatial operations for performance
- Understanding when to use routing vs geometry

**Key topics:**

- Decision framework: geometric operations vs routing APIs
- Distance calculations (crow flies vs crow drives)
- Proximity and containment checks
- Area and shape operations
- Routing and navigation patterns
- Clustering and optimization
- Hybrid approaches (combining tools)
- Common anti-patterns to avoid
- Performance and scale considerations

**Tool categories covered:**

- Offline geometric: distance, bearing, buffer, centroid, area, containment
- Routing APIs: directions, matrix, optimization, isochrone, map matching

[View skill →](./skills/mapbox-geospatial-operations/SKILL.md)

---

### 🔍 mapbox-search-integration

**Complete workflow for implementing Mapbox search in applications from discovery to production.**

Guides AI assistants through the entire search integration process: asking discovery questions, selecting the right product, implementing with best practices, and avoiding common pitfalls. Embodies collective knowledge from the Mapbox search team and customer learnings.

**Use when:**

- User needs to add search to their app
- Implementing location search or geocoding
- Need to ask the right questions about requirements
- Want production-ready search implementation
- Avoiding common integration mistakes

**Key workflow:**

1. **Discovery questions** - What to ask users (POIs? Addresses? Geographic scope? Platform?)
2. **Product selection** - Search Box API vs Geocoding API, SDK vs direct API
3. **Implementation patterns** - Complete code examples for web, iOS, Android
4. **Best practices** - Debouncing, session tokens, error handling, UX patterns
5. **Common pitfalls** - What goes wrong and how to avoid it

**Covers all platforms:**

- Web (Mapbox Search JS React/Web/Core, Vue, Angular, Next.js)
- iOS (Search SDK for iOS with UISearchController integration)
- Android (Search SDK for Android with SearchView integration)
- Node.js (Mapbox Search JS Core)

**Best practices from "the good parts":**

- ✅ Debouncing (prevent API spam)
- ✅ Session token management (cost optimization)
- ✅ Geographic filtering (better results)
- ✅ Error handling (all failure cases)
- ✅ Mobile UX (touch targets, keyboards)
- ✅ Accessibility (keyboard nav, ARIA)
- ✅ Caching strategies (high-volume apps)
- ✅ Token security (proper scoping)

[View skill →](./skills/mapbox-search-integration/SKILL.md)

---

### 🔍 mapbox-search-patterns

**Expert guidance on choosing the right search tool and parameters for geocoding, POI search, and location discovery.**

Helps AI assistants select between search_and_geocode, category_search, and reverse_geocode tools, and optimize parameters like proximity, bbox, country, limit, and more.

**Use when:**

- Choosing between search tools (specific names vs categories)
- Setting up geocoding or POI search
- Optimizing search parameters for accuracy
- Implementing "near me" searches
- Building autocomplete functionality
- Troubleshooting search results

**Key topics:**

- Tool selection decision matrix (brands vs categories vs coordinates)
- Parameter guidance (proximity, bbox, country, limit, types, ETA)
- Common patterns ("near me", route-based search, multilingual)
- Anti-patterns to avoid (missing proximity, wrong tool choice)
- Performance optimization (minimizing API calls, appropriate limits)
- Combining search with geospatial operations

**Search tools covered:**

- search_and_geocode_tool: Specific places, addresses, brands
- category_search_tool: Generic categories, plural queries
- reverse_geocode_tool: Coordinates to addresses

[View skill →](./skills/mapbox-search-patterns/SKILL.md)

---

### 🔄 mapbox-maplibre-migration

**Migration guide between Mapbox GL JS and MapLibre GL JS in both directions.**

Covers the fork history, API compatibility (~95% identical), token handling, style differences, and feature parity. Helps developers migrate in either direction or use both libraries together.

**Use when:**

- Migrating from Mapbox to MapLibre (or vice versa)
- Evaluating which library to use
- Understanding API compatibility
- Switching tile sources
- Combining MapLibre rendering with Mapbox APIs

**Key topics:**

- Fork history and license differences
- Package and import changes
- Token handling (Mapbox token vs no token)
- Style URL differences (mapbox:// vs OSM/custom)
- Feature parity comparison
- Plugin compatibility
- Migration in both directions
- When to choose each library
- Using both together

**Covers:**

- Step-by-step migration guides (both directions)
- API compatibility matrix (100% compatible vs minor differences)
- Common migration issues and solutions
- Decision guide (when to use which)
- Side-by-side code examples

[View skill →](./skills/mapbox-maplibre-migration/SKILL.md)

---

### ⚡ mapbox-web-performance-patterns

**Performance optimization patterns for building fast, efficient Mapbox GL JS web applications.**

Covers initialization waterfalls, bundle size, rendering performance, memory management, and web optimization. Patterns are prioritized by impact on user experience (Critical → High Impact → Optimization).

**Use when:**

- Optimizing map load time and time-to-interactive
- Reducing bundle size or implementing code splitting
- Debugging slow rendering or janky interactions
- Managing thousands of markers or large datasets
- Optimizing for web browsers and low-end hardware
- Preventing memory leaks in long-running applications

**Key topics:**

- Eliminating initialization waterfalls (parallel loading, data fetching)
- Bundle size optimization (code splitting)
- Marker performance (HTML vs Canvas vs Symbol layers, clustering)
- Data loading strategies (GeoJSON vs vector tiles, viewport-based loading)
- Event handling optimization (debouncing, throttling)
- Memory management (cleanup patterns, feature state)
- Web-specific optimizations (browser performance, touch events)

**Based on:** Performance principles from [Vercel's react-best-practices](https://vercel.com/blog/introducing-react-best-practices) and Mapbox GL JS patterns

[View skill →](./skills/mapbox-web-performance-patterns/SKILL.md)

---

### 🎨 mapbox-cartography

**Expert guidance on map design principles, color theory, visual hierarchy, typography, and cartographic best practices.**

**Use when:**

- Designing a new map style
- Choosing colors for map elements
- Making decisions about visual hierarchy
- Optimizing for specific use cases (navigation, data viz, etc.)
- Ensuring accessibility
- Creating themed maps (dark mode, vintage, etc.)

**Key topics:**

- Core cartographic principles (visual hierarchy, color theory)
- Typography best practices for maps
- Map context considerations (audience, platform, use case)
- Zoom level strategies
- Color palette templates
- Common mapping scenarios (restaurant finders, real estate, etc.)

[View skill →](./skills/mapbox-cartography/SKILL.md)

---

### 🔧 mapbox-web-integration-patterns

**Official integration patterns for Mapbox GL JS across popular web frameworks and Web Components.**

Covers React, Vue, Svelte, Angular, Next.js, and framework-agnostic Web Components (Custom Elements) with proper lifecycle management, token handling, and search integration. Based on Mapbox's `create-web-app` scaffolding tool.

**Use when:**

- Setting up Mapbox GL JS in a new web project
- Integrating Mapbox into a specific web framework
- Building framework-agnostic Web Components
- Creating reusable component libraries
- Adding Mapbox Search functionality
- Implementing proper cleanup and lifecycle management
- Debugging map initialization issues in web apps
- Converting between frameworks

**Key topics:**

- Framework-specific patterns (React hooks, Vue composition API, Svelte stores, Angular services)
- Web Components (Custom Elements, Shadow DOM, reactive attributes)
- Token management (environment variables across frameworks)
- Lifecycle management and cleanup (preventing memory leaks)
- Mapbox Search JS integration
- Common mistakes and how to avoid them
- SSR handling (Angular Universal, Next.js)
- Framework-agnostic patterns for maximum portability

[View skill →](./skills/mapbox-web-integration-patterns/SKILL.md)

---

### 📱 mapbox-ios-patterns

**Integration patterns for Mapbox Maps SDK on iOS with Swift, SwiftUI, UIKit, and mobile optimization.**

Covers Swift/SwiftUI integration, lifecycle management, token handling, offline maps, Navigation SDK, and battery/memory optimization for iOS devices.

**Use when:**

- Setting up Mapbox Maps SDK for iOS
- Integrating maps with SwiftUI or UIKit
- Managing token security in iOS apps
- Implementing offline map caching
- Adding turn-by-turn navigation
- Optimizing for battery life and memory
- Debugging crashes or performance issues on iOS

**Key topics:**

- SwiftUI UIViewRepresentable pattern
- UIKit lifecycle management (viewDidLoad, deinit)
- Token management (Info.plist, .xcconfig)
- Memory management and retain cycle prevention
- Offline map download and storage
- Navigation SDK integration
- Battery and network optimization
- Common iOS mistakes and solutions

[View skill →](./skills/mapbox-ios-patterns/SKILL.md)

---

### 🔄 mapbox-ios-swiftui-migration

**Move iOS Mapbox map and navigation screens from UIKit to SwiftUI.**

Covers the Mapbox parts of the screen (the SwiftUI `Map` view, `Viewport`, map content for styles and annotations, event modifiers, `MapReader`, and hosting Navigation SDK v3 views) and marks which SwiftUI APIs are stable and which are experimental. Keeps the map looking and behaving the same, one screen at a time.

**Use when:**

- Migrating a UIKit `MapView`, storyboard scene or `UIViewRepresentable` wrapper to the SwiftUI `Map`
- Estimating how much work it is to move map screens to SwiftUI
- Fixing a map that broke after moving to SwiftUI

**Key topics:**

- UIKit → SwiftUI mappings for Maps SDK v11
- Behavior changes surfaced as decisions (map recreation, one layer per annotation, draggable annotations, safe-area padding)
- Navigation SDK v3 screens with `NavigationMapView` hosted in SwiftUI
- Common SwiftUI mistakes (map in a toggling branch, camera events in `@State`, layers lost on style reload)

[View skill →](./skills/mapbox-ios-swiftui-migration/SKILL.md)

---

### 📱 mapbox-android-patterns

**Integration patterns for Mapbox Maps SDK on Android with Kotlin, Jetpack Compose, and mobile optimization.**

Covers Kotlin/Jetpack Compose integration, lifecycle management, token handling, offline maps, Navigation SDK, and battery/memory optimization for Android devices.

**Use when:**

- Setting up Mapbox Maps SDK for Android
- Integrating maps with Jetpack Compose or View system
- Managing token security in Android apps
- Implementing offline map caching
- Adding turn-by-turn navigation
- Optimizing for battery life and memory
- Debugging crashes or performance issues on Android

**Key topics:**

- Jetpack Compose AndroidView pattern
- Activity/Fragment lifecycle management
- Token management (BuildConfig, local.properties)
- Memory management and leak prevention
- Offline map download and storage
- Navigation SDK integration
- Battery and network optimization
- Common Android mistakes and solutions

[View skill →](./skills/mapbox-android-patterns/SKILL.md)

---

### 🩺 mapbox-ios-maps-audit

**Audit an iOS app's Mapbox Maps SDK v11 integration with a coding agent.**

Uses a catalog and checks prepared by Mapbox engineers. Finds outdated or deprecated API usage, functionality the app rebuilt that the SDK already provides, and known performance and correctness antipatterns. Reports each finding with a stable ID, confidence and false-positive risk. Read-only unless you ask for fixes.

**Use when:**

- Reviewing or health-checking a Mapbox Maps integration on iOS (UIKit or SwiftUI)
- Following up a Maps v10 → v11 migration
- Chasing slow, leaky or battery-hungry map screens

**Key topics:**

- Featureset Interactions, Feature State, partial GeoJSON updates, view annotations, viewport
- Runtime styling, annotation and camera antipatterns
- Observer tokens, threading, retain cycles and the deprecated-API sweep

[View skill →](./skills/mapbox-ios-maps-audit/SKILL.md)

---

### 🩺 mapbox-android-maps-audit

**Audit an Android app's Mapbox Maps SDK v11 integration with a coding agent.**

The same audit for Android, with its own catalog and checks for Views and Jetpack Compose.

**Use when:**

- Reviewing or health-checking a Mapbox Maps integration on Android
- Following up a Maps v10 → v11 migration
- Chasing slow, leaky or battery-hungry map screens

**Key topics:**

- Featureset Interactions, Feature State, style imports and slots, view annotations
- Runtime styling, annotation and camera antipatterns
- MapView lifecycle wiring, threading and memory hygiene

[View skill →](./skills/mapbox-android-maps-audit/SKILL.md)

---

### 🩺 mapbox-android-navigation-audit

**Audit an Android app's Mapbox Navigation SDK v3 integration with a coding agent.**

Runs alongside `mapbox-android-maps-audit`, which covers the map layer. Finds route progress math the SDK already provides, observer and lifecycle leaks, and Coordination API misuse.

**Use when:**

- Reviewing or health-checking a Navigation SDK v3 integration on Android
- Following up a Navigation v2 → v3 migration
- Chasing memory or lifecycle problems in navigation screens

**Key topics:**

- Route traversal and progress fields, rerouting and alternatives
- Observer registration and teardown, `MapboxNavigationObserver`
- Coordination API lifecycle and context

[View skill →](./skills/mapbox-android-navigation-audit/SKILL.md)

---

### 📋 mapbox-android-sdk-inventory

**Read-only inventory of what an Android app uses from the Mapbox SDKs today.**

Reports the declared and resolved version of every Mapbox dependency, the modules used, every Mapbox class, function, overload and constant the code calls with file and line, the parameters passed, and the non-code configuration. It describes and doesn't recommend. The full report goes to files, with a JSON record so two runs can be compared.

**Use when:**

- Answering "what do we use from Mapbox?"
- Comparing two runs, for example before and after a migration
- Checking exactly which options the app passes, such as route request parameters

**Key topics:**

- Declared and resolved dependency versions, per module and variant
- Call sites by API area, with lifecycle context
- Parameter values marked literal, constant, dynamic or SDK default
- Style, manifest, XML, offline and token locations (never token values)

[View skill →](./skills/mapbox-android-sdk-inventory/SKILL.md)

---

### 📋 mapbox-ios-sdk-inventory

**Read-only inventory of what an iOS app uses from the Mapbox SDKs today.**

Reports the declared and resolved version of every Mapbox package (Swift Package Manager, CocoaPods, Carthage), the targets that link them, every Mapbox type, method, initializer and constant the code calls with file and line, the parameters passed, and the non-code configuration. It describes and doesn't recommend. The full report goes to files, with a JSON record so two runs can be compared.

**Use when:**

- Answering "what do we use from Mapbox?"
- Comparing two runs, for example before and after a migration
- Checking exactly which options the app passes, such as route request parameters

**Key topics:**

- Declared and resolved package versions, per target and extension
- Call sites by API area, with lifecycle context and SPI imports
- Parameter values marked literal, constant, dynamic or SDK default
- Style, Info.plist, storyboard, offline and token locations (never token values)

[View skill →](./skills/mapbox-ios-sdk-inventory/SKILL.md)

---

### 🔄 mapbox-android-compose-migration

**Move Android Mapbox map and navigation screens from the View system to Jetpack Compose.**

Covers the Mapbox parts of the screen (the `MapboxMap` composable, viewport state, style and annotation composables, `MapEffect`, lifecycle, and Navigation SDK v3 wiring) and works alongside Google's XML-to-Compose skill for the rest of the screen. Keeps the map looking and behaving the same, one screen at a time.

**Use when:**

- Migrating an XML or `AndroidView`-wrapped `MapView` to Compose
- Estimating how much work it is to move map screens to Compose
- Fixing a map that broke after moving to Compose

**Key topics:**

- View → Compose mappings for Maps SDK v11
- Behavior changes surfaced as decisions (style slot, ornaments, camera on rotation)
- Navigation SDK v3 on a `MapboxMap` composable, with View-based UI components in `AndroidView`
- Common Compose mistakes (rerunning `MapEffect`, one layer per annotation, map recreation)

[View skill →](./skills/mapbox-android-compose-migration/SKILL.md)

---

### 📱 mapbox-flutter-patterns

**Official integration patterns for the Mapbox Maps SDK for Flutter (mapbox_maps_flutter) on iOS and Android with Dart.**

Covers installation, iOS/Android platform setup, access token configuration, `MapWidget` initialization, camera control, annotations with tap handling, user location, and loading GeoJSON. Based on official Mapbox documentation.

**Use when:**

- Installing and configuring `mapbox_maps_flutter` in a Flutter app
- Setting the Mapbox access token the right way
- Initializing a `MapWidget` with camera / style options
- Adding annotations (points, circles, lines, polygons) and handling taps
- Showing the user location puck
- Loading GeoJSON from app assets
- Troubleshooting iOS build failures after adding Mapbox

**Key topics:**

- Dependency setup and iOS deployment target requirements
- Access token configuration for Dart/iOS/Android
- `MapWidget` and camera/style initialization
- Annotations (points, circles, lines, polygons) and tap handling
- User location puck
- Loading GeoJSON from assets

[View skill →](./skills/mapbox-flutter-patterns/SKILL.md)

---

### 📐 mapbox-style-patterns

**Common style patterns, layer configurations, and recipes for typical mapping scenarios.**

**Use when:**

- Starting a new map style for a specific use case
- Looking for layer configuration examples
- Implementing common mapping patterns
- Optimizing existing styles
- Need proven recipes for typical scenarios

**Key topics:**

- Restaurant/POI finder pattern
- Real estate map pattern
- Data visualization base map pattern
- Navigation/routing map pattern
- Dark mode / night theme pattern
- Layer optimization patterns
- Common modifications (3D buildings, terrain, custom markers)

[View skill →](./skills/mapbox-style-patterns/SKILL.md)

---

### ✅ mapbox-style-quality

**Expert guidance on validating, optimizing, and ensuring quality of Mapbox styles.**

Covers validation, accessibility checks, and optimization techniques for production-ready styles.

**Use when:**

- Validating styles before production deployment
- Checking accessibility compliance (WCAG)
- Optimizing style file size and complexity
- Reviewing styles for common issues
- Setting up quality gates in CI/CD pipelines

**Key topics:**

- Style validation patterns
- Expression validation
- GeoJSON validation
- Color contrast checking (WCAG AA/AAA)
- Style optimization techniques
- Production readiness checklists

[View skill →](./skills/mapbox-style-quality/SKILL.md)

---

### 🔐 mapbox-token-security

**Security best practices for Mapbox access tokens.**

Covers scope management, URL restrictions, rotation strategies, and incident response.

**Use when:**

- Creating new tokens
- Deciding between public vs secret tokens
- Setting up token restrictions
- Implementing token rotation
- Investigating security incidents
- Conducting security audits

**Key topics:**

- Token types and when to use them (public, secret, temporary)
- Scope management (principle of least privilege)
- URL restrictions and patterns
- Token storage and handling
- Rotation strategies
- Monitoring and auditing
- Incident response plans

[View skill →](./skills/mapbox-token-security/SKILL.md)

---

### 📍 mapbox-store-locator-patterns

**Common patterns for building store locators, restaurant finders, and location-based search applications.**

Comprehensive guide covering marker display strategies, filtering, distance calculation, interactive lists synced with maps, and directions integration. Perfect for building any location-based finder application.

**Use when:**

- Building store locator or restaurant finder applications
- Displaying multiple locations on a map with interactive lists
- Need filtering by category, distance, or search term
- Calculate distances from user location
- Show location details in popups or panels
- Integrate directions to selected locations

**Key topics:**

- Marker strategies (HTML markers, symbol layers, clustering) based on location count
- Interactive list/map synchronization
- Search and category filtering
- User location and distance calculation (Haversine formula)
- Directions API integration
- Performance optimization (debouncing, lazy loading, virtual scrolling)
- Layout patterns (sidebar, overlay, mobile-responsive)

**Covers all marker strategies:**

- **< 100 locations**: HTML Markers with `mapboxgl.Marker()`
- **100-1000 locations**: Symbol layers with GeoJSON
- **> 1000 locations**: Clustering with aggregation

**Common use cases:**

- Store locators for retail chains
- Restaurant finders with category filters
- Office location directories
- Real estate property search
- Event venue finders
- Service provider locators

**Complete implementation:**

- GeoJSON data structure
- Map initialization and marker display
- Interactive listing component
- Search/filter functionality
- Distance calculation and sorting
- Popup/detail views
- Directions integration
- Responsive layouts

[View skill →](./skills/mapbox-store-locator-patterns/SKILL.md)

---

### 🧭 mapbox-navigation-patterns

**Quick reference for implementing navigation and routing with Mapbox Directions API and Navigation SDKs.**

Covers web routing, turn-by-turn navigation, multi-stop routes, optimization, traffic-aware routing, and voice guidance across Web, iOS, and Android platforms.

**Use when:**

- Implementing routing and directions in applications
- Adding turn-by-turn navigation (iOS/Android)
- Building delivery route optimization
- Showing traffic-aware routes
- Need voice guidance for navigation
- Calculating ETAs or route alternatives

**Key topics:**

- Directions API for web (basic routes, alternatives, multi-stop, optimization)
- Navigation SDK for iOS (SwiftUI + wrapped NavigationViewController default; Core custom UI opt-in)
- Navigation SDK for Android (NavigationView, custom UI, route progress)
- Traffic-aware routing with congestion data
- Route caching and performance optimization
- Error handling and best practices

**Covers all platforms:**

- Web (Directions API with Mapbox GL JS)
- iOS (Navigation SDK for iOS — SwiftUI + drop-in NavigationViewController by default)
- Android (Navigation SDK for Android with Kotlin)

**Common patterns:**

- Basic route display on map
- Alternative routes comparison
- Multi-stop waypoint routing (up to 25 waypoints)
- Route optimization for deliveries
- Turn-by-turn instruction display
- Traffic congestion visualization
- Voice-guided navigation
- Ride-sharing ETA calculations

[View skill →](./skills/mapbox-navigation-patterns/SKILL.md)

---

### 🔄 mapbox-google-maps-migration

**Comprehensive migration guide for developers moving from Google Maps Platform to Mapbox GL JS.**

Covers API equivalents, coordinate order gotchas, pattern translations, and step-by-step migration strategies with side-by-side code examples.

**Use when:**

- Migrating an existing Google Maps application to Mapbox
- Evaluating Mapbox as a Google Maps alternative
- Learning Mapbox with Google Maps background
- Translating Google Maps patterns to Mapbox
- Troubleshooting migration issues

**Key topics:**

- API equivalents (Map, Marker, Polygon, InfoWindow, etc.)
- Critical differences (lng,lat vs lat,lng coordinate order)
- Event mapping and handling changes
- Markers: Object-oriented vs data-driven approaches
- Geocoding, directions, and clustering comparisons
- Performance considerations (WebGL vs DOM)
- Custom styling: Map types vs style URLs
- Step-by-step migration strategy and checklist
- When NOT to migrate guidance

**Covers all major features:**

- Map initialization and configuration
- Markers (individual and data-driven)
- Popups/info windows
- Polygons, polylines, shapes
- Custom icons and symbols
- Geocoding and reverse geocoding
- Directions/routing
- Clustering (built-in vs MarkerClusterer)
- Controls and UI elements
- Framework integration (React, Vue, etc.)

[View skill →](./skills/mapbox-google-maps-migration/SKILL.md)

---

### 🔄 mapbox-ios-maps-v10-to-v11-migration

**Migrate an iOS app from Mapbox Maps SDK v10 to v11 with a coding agent.**

Runs a five-step workflow: inventory every v10 symbol, plan the work by area with effort and blockers, migrate one area at a time, verify, and report. Migrates to the current recommended v11 APIs instead of porting line by line, and never changes the app's style.

**Use when:**

- Upgrading an iOS app from Maps SDK v10 to v11
- Estimating how much work a v10 → v11 migration is
- Fixing a build that broke after bumping to v11

**Key topics:**

- v10 → v11 mappings for UIKit and SwiftUI
- Tap handling → Featureset Interactions; selection by source rewrite → Feature State
- Typed events and subscription tokens
- Behavior changes surfaced as decisions (default style now Standard, puck bearing, 3D puck scale)
- Access token, location provider, offline and HTTP interceptor changes
- Inventory, plan, decision log and migration summary templates

[View skill →](./skills/mapbox-ios-maps-v10-to-v11-migration/SKILL.md)

---

### 🔄 mapbox-android-maps-v10-to-v11-migration

**Migrate an Android app from Mapbox Maps SDK v10 to v11 with a coding agent.**

The same five-step workflow as the iOS skill, with Android mappings for Kotlin, Java, Views and Jetpack Compose.

**Use when:**

- Upgrading an Android app from Maps SDK v10 to v11
- Estimating how much work a v10 → v11 migration is
- Fixing a build that broke after bumping to v11

**Key topics:**

- v10 → v11 mappings for Views and Jetpack Compose
- Tap handling → Featureset Interactions; selection by source rewrite → Feature State
- Behavior changes surfaced as decisions (default style now Standard, built-in style constants, puck bearing)
- Access token, location engine, offline and HTTP interceptor changes
- Inventory, plan, decision log and migration summary templates

[View skill →](./skills/mapbox-android-maps-v10-to-v11-migration/SKILL.md)

---

### 🧭 mapbox-ios-navigation-v2-to-v3-migration

**Migrate an iOS app from Mapbox Navigation SDK v2 to v3 with a coding agent.**

The same five-step workflow as the Maps migration skill, which it uses for the map layer (Navigation v3 requires Maps v11). Focuses on what changes behavior: removed decision callbacks, the app's own telemetry hooks, and the move to Swift Package Manager.

**Use when:**

- Upgrading an iOS app from Navigation SDK v2 to v3
- Estimating how much work a v2 → v3 migration is
- Fixing a build that broke after bumping to v3

**Key topics:**

- v2 → v3 mappings for `MapboxNavigationCore` and `MapboxNavigationUIKit`
- Behavior changes as decisions: reroute veto, arrival and leg advancing, location discarding, custom routing
- App telemetry hooks: every v2 callback mapped to its v3 source, with data that is lost called out
- CocoaPods or Carthage to Swift Package Manager, Swift concurrency, provider lifecycle, SPI-only features
- Staged rollout with v2 and v3 implementations behind one app interface

[View skill →](./skills/mapbox-ios-navigation-v2-to-v3-migration/SKILL.md)

---

### 🧭 mapbox-android-navigation-v2-to-v3-migration

**Migrate an Android app from Mapbox Navigation SDK v2 to v3 with a coding agent.**

The same five-step workflow as the Maps migration skill, which it uses for the map layer (Navigation v3 requires Maps v11). Focuses on what changes behavior: removed hooks, the app's own telemetry, and Drop-in UI.

**Use when:**

- Upgrading an Android app from Navigation SDK v2 to v3
- Estimating how much work a v2 → v3 migration is
- Fixing a build that broke after bumping to v3

**Key topics:**

- v2 → v3 mappings, including the move to `com.mapbox.navigationcore` artifacts
- Behavior changes as decisions: reroute control, automatic alternatives, replay, speed limit units
- App telemetry hooks: every v2 observer mapped to its v3 source, with data that is lost called out
- Drop-in UI: a copy of the public v2 Drop-in sources adapted to v3 (recommended, on approval), the UX Framework, or the app's own UI
- Build toolchain upgrade (AGP 8, R8 rules) and staged rollout

[View skill →](./skills/mapbox-android-navigation-v2-to-v3-migration/SKILL.md)

---

### 📊 mapbox-data-visualization-patterns

**Patterns for visualizing data on Mapbox maps.**

Covers choropleth maps, heat maps, clustering, bubble charts, 3D extrusions, and animated data layers. Includes data-driven styling with style expressions, color scales, and performance optimization.

**Use when:**

- Creating choropleth maps for statistics or demographics
- Building heat maps for point density visualization
- Clustering large datasets of point features
- Implementing 3D building or elevation extrusions
- Applying data-driven styles based on feature properties
- Animating data over time

**Key topics:**

- Visualization type selection (choropleth, heat map, clustering, bubble, 3D, flow)
- Style expressions for data-driven rendering
- Color scales and interpolation
- GeoJSON data structures
- Layer type selection (`fill`, `heatmap`, `circle`, `fill-extrusion`, `line`)
- Performance optimization for large datasets

[View skill →](./skills/mapbox-data-visualization-patterns/SKILL.md)

---

### 🤖 mapbox-mcp-devkit-patterns

**Integration patterns for Mapbox MCP DevKit Server in AI coding assistants.**

Setup and usage guide for the [Mapbox MCP DevKit Server](https://github.com/mapbox/mcp-devkit-server) — an MCP server for AI coding workflows. Covers style management, token creation, data validation, and documentation access through Claude Code, Cursor, and other AI assistants.

**Use when:**

- Setting up Mapbox MCP DevKit in Claude Code, Cursor, Claude Desktop, or VS Code
- Creating and iterating on map styles with AI assistance
- Generating scoped access tokens for different environments
- Validating GeoJSON, style expressions, or checking color contrast
- Looking up Mapbox documentation through your AI coding assistant

**Key topics:**

- Setup for Claude Code, Claude Desktop, Cursor, VS Code with Copilot
- Style management (create, update, preview, compare, validate)
- Token management with scoped permissions and URL restrictions
- GeoJSON and style expression validation
- Geographic utilities (bounding boxes, coordinate conversion)
- Dev/staging/prod environment setup

[View skill →](./skills/mapbox-mcp-devkit-patterns/SKILL.md)

---

### 🌐 mapbox-mcp-runtime-patterns

**Integration patterns for Mapbox MCP Server in AI applications and agent frameworks.**

Patterns for integrating the [Mapbox MCP Server](https://github.com/mapbox/mcp-server) into production AI applications. Covers all major Python and TypeScript agent frameworks with working examples and correct API usage.

**Use when:**

- Integrating geospatial capabilities into AI agents (Pydantic AI, CrewAI, Smolagents, LangChain, Mastra)
- Building location-aware applications (real estate, food delivery, travel planning)
- Choosing between offline Turf.js tools vs. Mapbox API tools
- Optimizing geospatial operations (caching, batching, tool selection)
- Building Zillow-style, DoorDash-style, or TripAdvisor-style AI features

**Key topics:**

- Framework-specific patterns (Pydantic AI, CrewAI, Smolagents, LangChain, Mastra)
- Offline tools (distance, bearing, point-in-polygon, area — free, instant)
- API tools (directions, geocoding, isochrone, POI search — real-time data)
- Correct coordinate format (`{longitude, latitude}` objects)
- Tool description writing for accurate LLM tool selection
- Performance optimization and error handling

[View skill →](./skills/mapbox-mcp-runtime-patterns/SKILL.md)

---

### 🛰️ mapbox-location-grounding

**Compose Mapbox MCP tools to produce grounded, cited location-aware responses from live data instead of training data.**

Teaches AI assistants how to ground location-aware responses in live Mapbox data by composing MCP tools into a structured, cited answer, instead of relying on stale or hallucinated training data for place names, POIs, ratings, or travel times.

**Use when:**

- Answering "what's near [location]?" or describing a neighborhood/area
- Finding places within walking/driving distance
- Answering travel-time or distance questions between locations
- Building real estate, travel, mobility, or local discovery features
- Any location question where accuracy, recency, or travel time matters

**Key topics:**

- Preferring `ground_location_tool` for one-call grounding (reverse geocoding, POI search, place details, isochrone)
- Manual tool composition fallback when `ground_location_tool` isn't available
- Category/subcategory query conventions vs. unsupported attribute preferences
- Citing data sources in the final response

[View skill →](./skills/mapbox-location-grounding/SKILL.md)

---

### 🗺️ mapbox-map-display

**Show Mapbox MCP Server tool results on an interactive map with `render_map_tool`.**

Teaches the model to hand tool results to the [Mapbox MCP Server](https://github.com/mapbox/mcp-server)'s `render_map_tool` by reference, so maps show the real data without copying coordinates into the conversation. Also served by the Mapbox MCP Server itself over the MCP Skills extension.

**Use when:**

- The user wants to see places, routes, drive-time areas or other tool results on a map
- One question needs several results on one map (a route plus places along it)
- Only some of a search's results should be shown

**Not for:** building a web page or app. Write Mapbox GL JS code for that (see mapbox-web-integration-patterns).

**Key topics:**

- Passing `mapboxRender.ref` values unchanged in `payload_refs`
- Combining several refs on one map, with a short summary
- Hand-placed markers with `mapbox_id` for a filtered subset
- Restyling the base map (night lighting, satellite)
- When `static_map_image_tool` is right instead (only for an explicit image file)

[View skill →](./skills/mapbox-map-display/SKILL.md)

---

### ⏱️ mapbox-reachability-analysis

**Find places within a travel time or distance of a location and map them with the reachable area.**

Answers "what's within a 10 minute walk?" with the area a person can actually reach, not a straight-line radius, using the [Mapbox MCP Server](https://github.com/mapbox/mcp-server)'s tools. Also served by the Mapbox MCP Server itself over the MCP Skills extension.

**Use when:**

- Finding places of a kind within a walk, drive or cycle of a location
- Site selection and coverage questions (which stores are within 20 minutes of a warehouse)

**Key topics:**

- `isochrone_tool` → `bbox_tool` → `category_search_tool` → `points_within_polygon_tool` → `render_map_tool`
- Dropping results that fall in the bounding box's corners
- Answering with counts, mode and time, and what to do when the 25-result cap is hit
- `matrix_tool` for exact travel times to each place

[View skill →](./skills/mapbox-reachability-analysis/SKILL.md)

---

## How Skills Work

### With Claude Code

Skills in this repository are automatically discovered by Claude Code when placed in:

```bash
# Install all skills
npx skills add mapbox/mapbox-agent-skills

# Or manually symlink (for development)
mkdir -p .claude
ln -s ~/git/mapbox-agent-skills/skills .claude/skills
```

Skills are automatically activated when relevant to your task.

### With Cursor

```bash
npx skills add mapbox/mapbox-agent-skills -a cursor
```

### With VS Code (GitHub Copilot)

```bash
npx skills add mapbox/mapbox-agent-skills -a vscode
```

### With Other AI Assistants

The `skills` CLI supports: OpenCode, Codex, Antigravity, and more. Run `npx skills add --help` for full list.

### Manual Installation

If your AI assistant doesn't support the `skills` CLI, you can copy skill files directly:

```bash
# For Claude Code — copy SKILL.md into .claude/skills/
mkdir -p .claude/skills/mapbox-web-performance-patterns
curl -o .claude/skills/mapbox-web-performance-patterns/SKILL.md \
  https://raw.githubusercontent.com/mapbox/mapbox-agent-skills/main/skills/mapbox-web-performance-patterns/SKILL.md

# For Codex, Copilot, and other AGENTS.md-based tools — copy to project root
curl -O https://raw.githubusercontent.com/mapbox/mapbox-agent-skills/main/skills/mapbox-web-performance-patterns/AGENTS.md
```

## Example Usage

Once installed, skills activate automatically when relevant:

### Performance Optimization

👤 User: "My Mapbox map with 5,000 restaurant markers is slow. How do I optimize it?"

🤖 Claude: [Uses mapbox-web-performance-patterns skill]

"Based on the marker performance thresholds:

- < 100 markers: HTML markers OK
- 100-1,000: Use Symbol layers (GeoJSON)
- 1,000-10,000: Clustering required
- > 10,000: Server-side clustering

For 5,000 markers, you need clustering. Here's the pattern..."

### Framework Integration

👤 User: "Set up Mapbox in my React app"

🤖 Claude: [Uses mapbox-web-integration-patterns skill]

"I'll use the React pattern with useRef + useEffect:

```jsx
import { useRef, useEffect } from 'react';
import mapboxgl from 'mapbox-gl';
import 'mapbox-gl/dist/mapbox-gl.css';

function MapComponent() {
  const mapRef = useRef(null);
  const mapContainerRef = useRef(null);

  useEffect(() => {
    mapboxgl.accessToken = import.meta.env.VITE_MAPBOX_ACCESS_TOKEN;

    mapRef.current = new mapboxgl.Map({
      container: mapContainerRef.current,
      center: [-71.05953, 42.3629],
      zoom: 13
    });

    // CRITICAL: Cleanup to prevent memory leaks
    return () => {
      mapRef.current.remove();
    };
  }, []);

  return <div ref={mapContainerRef} style={{ height: '100vh' }} />;
}
```

Key points:

- Use useRef for both map instance and container
- Initialize in useEffect with empty deps []
- Always return cleanup function that calls map.remove()
- Never initialize map in render (causes infinite loops)"

### Map Design

👤 User: "Create a map style for a restaurant finder app"

🤖 Claude: [Uses mapbox-cartography + mapbox-style-patterns skills]

"For a restaurant finder, you need:

Design (from cartography skill):

- High contrast for restaurant markers
- Muted background (food photos will overlay)
- Clear street labels for navigation
- Mobile-optimized design

Style pattern (from style-patterns skill):
I'll apply the POI Finder pattern:

- Desaturated base map (#f5f5f5 background)
- Orange markers (#FF6B35) for visibility
- White roads on light gray background
- Simplified labels (only major streets)
  ..."

## How Skills Complement Mapbox MCP Server

These Agent Skills work together with the [Mapbox MCP DevKit Server](https://github.com/mapbox/mcp-devkit-server):

| Component                    | Purpose               | Example                                 |
| ---------------------------- | --------------------- | --------------------------------------- |
| **Agent Skills** (this repo) | Provide expertise     | Performance patterns, design principles |
| **MCP Tools**                | Execute actions       | `create_style_tool`, `list_tokens_tool` |
| **MCP Prompts**              | Orchestrate workflows | `create-and-preview-style` workflow     |

**Example workflow:**

```
User: "Create a high-performance map for my restaurant finder"

1. [mapbox-cartography skill] → Understands restaurant maps need high contrast, muted background
2. [mapbox-token-security skill] → Creates token with only styles:read scope, URL restrictions
3. [mapbox-style-patterns skill] → Applies POI Finder pattern
4. [MCP style_builder_tool] → Generates style JSON
5. [MCP create_style_tool] → Creates style in Mapbox account
6. [mapbox-web-performance-patterns skill] → Recommends clustering for > 1,000 markers
7. [MCP preview_style_tool] → Generates preview link
```

## Examples

Want to see these skills in action? Check out the [`examples/`](./examples/) directory for both conversation transcripts and working code examples.

### 📝 Conversation Examples

Realistic conversation transcripts showing how AI assistants use the skills:

- [Web Performance Optimization](./examples/conversations/web-performance-optimization.md) - Optimizing a map with 5,000 markers using **mapbox-web-performance-patterns**
- [iOS SwiftUI Setup](./examples/conversations/ios-swiftui-setup.md) - Setting up Mapbox in SwiftUI using **mapbox-ios-patterns**
- [Android Jetpack Compose Setup](./examples/conversations/android-compose-setup.md) - Integrating Mapbox with Compose using **mapbox-android-patterns**
- [Restaurant Finder Design](./examples/conversations/restaurant-finder-design.md) - Designing a map style using **mapbox-cartography** + **mapbox-style-patterns**

### 💻 Working Code Examples

Complete, runnable applications following skill patterns:

**Web:**

- [react-map-basic](./examples/web/react-map-basic/) - Basic React integration with proper lifecycle management
- [performance-optimized](./examples/web/performance-optimized/) - Advanced patterns: clustering, parallel loading, throttling

**iOS:**

- [SwiftUIMapExample](./examples/ios/SwiftUIMapExample/) - SwiftUI integration with UIViewRepresentable pattern

**Android:**

- [ComposeMapExample](./examples/android/ComposeMapExample/) - Jetpack Compose integration with AndroidView pattern

Each example includes:

- ✅ Complete, working code
- ✅ Detailed README explaining patterns
- ✅ Comments highlighting key practices
- ✅ Setup and troubleshooting instructions

[**→ Browse all examples**](./examples/)

## Development

### Structure

Each skill follows this structure:

```
skill-name/
├── SKILL.md              # Main skill file (required)
│   ├── YAML frontmatter  # name, description
│   └── Markdown content  # Instructions and guidance
└── [optional files]      # Additional resources
```

### Creating Custom Skills

1. Create a new directory in `skills/`
2. Create `SKILL.md` with YAML frontmatter and instructions
3. Add reference materials (optional)
4. Test with Claude Code or Cursor
5. Submit a pull request

**Guidelines:**

- Keep instructions clear and actionable
- Provide concrete examples
- Include decision trees when applicable
- Reference official Mapbox documentation
- Test with real scenarios

### Testing

To test skills locally:

```bash
# Clone repo
git clone https://github.com/mapbox/mapbox-agent-skills.git
cd mapbox-agent-skills

# Install in Claude Code
npx skills add . -a claude-code

# Or symlink for development
mkdir -p .claude
ln -s $(pwd)/skills .claude/skills
```

Test with prompts like:

**Web:**

- "How do I optimize a Mapbox map with 50,000 markers?"
- "What's the best way to load large GeoJSON files?"
- "Set up Mapbox in my React app with proper cleanup"
- "Create a dark mode map style"

**iOS:**

- "Add Mapbox to my SwiftUI app"
- "How do I prevent memory leaks in my iOS map?"
- "Download offline maps for iOS"
- "Integrate Navigation SDK in my iOS app"

**Android:**

- "Integrate Mapbox with Jetpack Compose"
- "Handle lifecycle properly in my Android map Fragment"
- "Optimize battery usage for Android maps"
- "Set up offline regions for Android"

## Resources

**Mapbox Documentation:**

- [Mapbox Documentation](https://docs.mapbox.com)
- [Mapbox GL JS (Web)](https://docs.mapbox.com/mapbox-gl-js/guides/)
- [Maps SDK for iOS](https://docs.mapbox.com/ios/maps/guides/)
- [Maps SDK for Android](https://docs.mapbox.com/android/maps/guides/)
- [Mapbox Style Specification](https://docs.mapbox.com/style-spec/)
- [Mapbox Tutorials](https://docs.mapbox.com/help/tutorials/)

**Related Tools:**

- [Mapbox MCP DevKit Server](https://github.com/mapbox/mcp-devkit-server)

## Contributing

We welcome contributions of new skills or improvements to existing ones! Please see our [Contributing Guide](./CONTRIBUTING.md) for detailed instructions on creating skills, testing, and submitting pull requests.

For questions or suggestions, please [open an issue](https://github.com/mapbox/mapbox-agent-skills/issues).

## License

MIT License - see [LICENSE](LICENSE.md) file for details.

---

**Related Projects:**

- [Mapbox MCP DevKit Server](https://github.com/mapbox/mcp-devkit-server) - MCP server with tools for Mapbox development
- [Mapbox GL JS](https://github.com/mapbox/mapbox-gl-js) - JavaScript library for interactive web maps
- [Maps SDK for iOS](https://docs.mapbox.com/ios/maps/guides/) - Native iOS mapping SDK
- [Maps SDK for Android](https://docs.mapbox.com/android/maps/guides/) - Native Android mapping SDK
- [Vercel Agent Skills](https://github.com/vercel-labs/agent-skills) - Agent Skills for React and Next.js
