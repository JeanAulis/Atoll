# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build & Run

```bash
open DynamicIsland.xcodeproj     # Open in Xcode
# Cmd+R to build and run (targets macOS 14.0+)
```

The project uses Swift Package Manager for all dependencies (no CocoaPods/Carthage). Dependencies are resolved automatically by Xcode.

There are no project-level unit test targets. SPM packages under `build/DerivedData/SourcePackages/checkouts/` have their own test suites.

## Architecture

Atoll is a **macOS menu bar app** that renders a Dynamic Island-style overlay anchored to the MacBook notch. It presents system controls, media playback, stats, and widgets in a SwiftUI window positioned at the notch cutout.

### Entry point

`DynamicIslandApp.swift` — `@main` on `DynamicNotchApp`. The app uses an `AppDelegate` (`NSApplicationDelegate`) that:
- Creates one `NSWindow` per connected `NSScreen` (each with its own `DynamicIslandViewModel`)
- Manages lifecycle: screen lock/unlock hide/restore, display connection changes, onboarding
- Hosts extension services (`ExtensionXPCServiceHost`, `ExtensionRPCServer`)
- Issues a distributed notification on termination so companion processes know the app quit

There is no `WindowGroup` or `DocumentGroup` — windows are created imperatively in `AppDelegate`.

### Core state layer

- **`DynamicIslandViewCoordinator`** — singleton that drives tab navigation (`currentView: NotchViewType`) and sneak-peek expansion state (`expandingView`). The "which tab is active" source of truth.
- **`DynamicIslandViewModel`** — per-screen ObservableObject managing notch open/closed state, hover detection, drag-and-drop zones, auto-close suppression tokens, and popover-active tracking.

All feature managers are singletons (`*.shared`), created eagerly in `AppDelegate` and observed by `ContentView` via `@ObservedObject`. New managers follow this same pattern.

### ContentView

`ContentView.swift` is the root view body. It observes ~15 managers and ~30 `@Default` settings directly. Notch sizing (`dynamicNotchSize`) is computed with per-tab height rules (e.g., timer gets 250pt, terminal gets a fraction of screen height, clipboard respects a dynamic layout preference).

### Feature structure

```
managers/     # ~65 singleton managers — one per feature domain
components/   # SwiftUI views organized by feature folder
models/       # Shared data types, view models, constants
extensions/   # SwiftUI View/NSImage/URL extensions
helpers/      # Utility wrappers (AppleScript, IOKit, permissions, audio)
enums/        # Shared enums (TimerDisplayMode, generic app types)
services/     # XPC/RPC extension services
utils/        # Low-level system access (SMC, IOReg, CPU sensors, logging)
audio/        # C++/ObjC real-time audio capture bridge + Swift AudioTap
metal/        # Metal shader for audio visualizer
MediaControllers/  # Per-service media adapters (Apple Music, Spotify, Amazon, etc.)
```

### Extension system

Atoll supports third-party extensions via `AtollExtensionKit` (separate SPM package). Extensions can provide:
- **Notch Experiences** — custom SwiftUI views rendered inside the notch
- **Live Activities** — content shown in the lock screen widget and notch

Extension communication flows through `services/Extensions/` (XPC service host, RPC server, distributed notifications).

### Native code bridge

`audio/AudioBridge.h` is the single ObjC bridging header. It exposes a C++ audio processor (`AudioProcessor.cpp`) that captures system audio output for the real-time waveform visualizer. `AudioTap.swift` wraps the low-level capture. The visualizer uses a Metal shader (`visualizer.metal`).

### Lock screen

`LockScreenManager` + `LockScreenPanelManager` manage a separate window rendered via `SkyLightWindow` that appears above the lock screen, showing media controls, weather, timers, reminders, and calendar widgets.

### Key dependencies

| Package | Purpose |
|---|---|
| `Defaults` | Typed UserDefaults wrapper (all settings are `@Default` keys) |
| `Sparkle` | In-app updates |
| `SkyLightWindow` | Lock screen overlay rendering |
| `KeyboardShortcuts` | Global keyboard shortcut management |
| `Lottie` (lottie-spm) | Animation playback |
| `SwiftTerm` | In-notch terminal emulator |
| `AtollExtensionKit` | Third-party extension SDK |
| `open-meteo` | Weather data for lock screen widget |

## i18n

The project uses `Localizable.xcstrings` (Xcode String Catalog format). Chinese localization is in `zh-Hans.lproj/`. The app forces `zh-Hans` as the preferred language at launch (`UserDefaults.standard.set(["zh-Hans"], forKey: "AppleLanguages")`).

## Notch window model

- Each display gets its own `NSWindow` backed by `DynamicIslandWindow` (custom `NSWindow` subclass in `components/Notch/DynamicIslandWindow.swift`)
- The window is borderless, transparent, level `.floating` or `.modalPanel` depending on state, and positioned at the notch cutout
- `NotchSpaceManager` handles notch-aware positioning across different Mac models
