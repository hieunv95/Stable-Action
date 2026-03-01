# Copilot Instructions for Stable Action

## Project scope
- `Stable Action` is a single-target SwiftUI iOS app (`Stable Action.xcodeproj`) focused on horizon-locked video capture.
- Core behavior: **Normal mode** shows full camera preview; **Action mode** applies roll + translation stabilization and records the processed crop.
- There are no test targets in this repo; validate changes by building/running on a physical iPhone.

## Runtime architecture (read these first)
- App entry: `Stable_ActionApp.swift` -> `ContentView`.
- `ContentView.swift` owns two state objects:
  - `CameraManager` (AVCapture session, recording, frame processing)
  - `MotionManager` (CoreMotion roll + translation offsets)
- `ContentView` wires `camera.motionSnapshotProvider = motion.snapshot()` on `onAppear`, then starts both managers.
- Preview strategy in `ContentView`:
  - `CameraPreview` (AVCaptureVideoPreviewLayer) for Normal mode
  - `CameraPreview2` (Metal/CIImage renderer) for Action mode
  - Both views stay mounted; UI switches with opacity/zIndex (do not replace with conditional mount/unmount without reason).

## Stabilization/data flow details
- `CameraManager` uses three queues with strict responsibilities:
  - `sessionQueue`: session config, lens switching, focus, start/stop
  - `dataOutputQueue`: per-frame processing + asset writer
  - `motionQueue` (inside `MotionManager`): motion updates
- Action-mode frame path in `CameraManager.processVideoFrame`:
  1. Rotate sensor buffer to portrait (`.oriented(.right)`)
  2. Apply low-pass smoothing to motion snapshot
  3. Counter-rotate by `-roll`
  4. Crop to centered 3:4 rectangle with translation shift
  5. Send processed `CIImage` to `previewFrameHandler`
  6. Append processed pixel buffer to `AVAssetWriter` when recording
- **Critical coupling:** crop constants must stay aligned between `CameraManager` and overlay math in `HorizonRectangleView.swift` (`cropFraction`, 3:4 aspect, `* 0.9` margin scale).

## Conventions specific to this repo
- `actionModeEnabled` auto-switches lens (`.ultraWide` for Action, `.wide` for Normal) and stabilization mode.
- Normal mode intentionally bypasses CI pipeline (`processVideoFrame` returns early when Action is off).
- Tap-to-focus uses normalized device points:
  - `CameraPreview` converts layer point via `captureDevicePointConverted(...)`
  - `CameraPreview2` computes normalized point from view bounds
- Threading model relies on `nonisolated(unsafe)` vars in `CameraManager`; keep queue ownership clear before adding shared mutable state.

## Build/run/debug workflow
- Open in Xcode: `open "Stable Action.xcodeproj"`
- Build from CLI (macOS): `xcodebuild -project "Stable Action.xcodeproj" -scheme "Stable Action" -configuration Debug -destination 'generic/platform=iOS' CODE_SIGNING_ALLOWED=NO build`
- Use a physical iPhone for meaningful validation (camera + gyroscope features are unavailable/limited in Simulator).
- If recordings fail to save, inspect Photos add-only permission path handled in `CameraManager.saveVideoToLibrary`.

## Legacy/low-signal files
- `CropMaskView.swift`, `ViewfinderMaskOverlay.swift`, `PreviewLayerProxy.swift`, and `PhotoCaptureDelegate.swift` are currently not wired from `ContentView`.
- Prefer editing active pipeline files first unless intentionally reactivating legacy components.
