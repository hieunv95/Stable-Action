# Stable Action - Agent Instructions

## Project overview

Native iOS camera app (Swift/SwiftUI) that replicates Samsung Galaxy S26 Ultra "Super Steady Horizon Lock" for iPhone. Single Xcode target, zero third-party dependencies, no test targets. See `README.md` and `.github/copilot-instructions.md` for architecture details.

## Cursor Cloud specific instructions

### Environment constraints

This is an iOS-only Xcode project. **It cannot be built or run on the Linux cloud VM** — building requires macOS with Xcode 26.2+, and meaningful testing requires a physical iPhone (camera + gyroscope). The cloud environment is set up for linting and syntax checking only.

### Available tools on the cloud VM

| Tool | Location | Purpose |
|---|---|---|
| Swift 6.0.3 toolchain | `/opt/swift/usr/bin/swift` | Syntax parsing via `swiftc -parse` |
| SwiftLint 0.58.2 | `/usr/local/bin/swiftlint` | Code style linting |

Both are on `PATH` (configured in `~/.bashrc`). The `LINUX_SOURCEKIT_LIB_PATH` env var is also set for SwiftLint's SourceKit integration.

### Lint

```sh
swiftlint lint "Stable Action/"
```

This checks all 11 Swift source files. The project has no `.swiftlint.yml` config, so default rules apply. Existing code has ~86 warnings/errors (mostly short identifier names and colon spacing) — these are pre-existing style issues, not compilation errors.

### Syntax check

```sh
for f in "Stable Action/"*.swift; do swiftc -parse "$f"; done
```

This validates Swift syntax without resolving imports. All files should parse cleanly. Note: `swiftc -parse` only checks syntax — it does not verify iOS framework usage (AVFoundation, CoreMotion, etc.) since the iOS SDK is unavailable on Linux.

### Build (macOS only)

Per `.github/copilot-instructions.md`:
```sh
xcodebuild -project "Stable Action.xcodeproj" -scheme "Stable Action" -configuration Debug -destination 'generic/platform=iOS' CODE_SIGNING_ALLOWED=NO build
```

### Key files

- `Stable Action/ContentView.swift` — main UI, wires `CameraManager` + `MotionManager`
- `Stable Action/CameraManager.swift` — AVCapture session, frame processing, recording
- `Stable Action/HorizonRectangleView.swift` — stabilization overlay math (crop constants coupled with `CameraManager`)
- `.github/copilot-instructions.md` — detailed architecture and threading notes
