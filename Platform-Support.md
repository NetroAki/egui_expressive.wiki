# Platform Support

`egui_expressive` is built on egui/eframe, so the codebase is designed to be portable. Public support claims are still evidence-scoped: each platform needs a build/runtime artifact before it is described as validated.

## Current status

| Platform | Status | Evidence |
| --- | --- | --- |
| Linux | validated | Local virtual-desktop smoke passes on X11/Xvfb/Openbox and Wayland/Sway/wlroots, including normal/high-DPI screenshots, lifecycle checks, resize/focus or focused-toplevel evidence, and log scans. |
| Web | validated-bounded | The Web harness builds for `wasm32-unknown-unknown` and runs in Chromium loopback with visible screenshots and resize checks. |
| Android | validated-bounded | The shared showcase APK builds and runs on an API 35 x86_64 emulator with visible portrait/landscape/resume screenshots and log scans. |
| Windows | planned | Compile checks exist; runtime support needs a Windows visible-render artifact. |
| macOS | planned | Runtime support needs a macOS host/runner artifact. |
| iOS | planned | Runtime support needs simulator or device evidence. |

## Linux smoke commands

```bash
ARTIFACT_DIR=/tmp/egui-expressive-linux-x11 \
CARGO_TARGET_DIR=/tmp/egui-expressive-linux-x11-target \
  tools/linux_cross_platform_smoke.sh

ARTIFACT_DIR=/tmp/egui-expressive-linux-wayland \
CARGO_TARGET_DIR=/tmp/egui-expressive-linux-wayland-target \
  tools/linux_wayland_sway_smoke.sh
```

## Boundaries

- Linux proof does not certify every distro, compositor, GPU driver, package format, accessibility portal, or real-user desktop configuration.
- Web proof does not certify every browser or WebView.
- Android proof is emulator evidence, not a full device/store matrix.
- Windows, macOS, and iOS remain planned until runtime artifacts are added.
