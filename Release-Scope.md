# Release Scope

`egui_expressive` `0.1.0` is an initial public pre-1.0 release.

## What is in scope

- Core egui-native drawing, styling, state, interaction, layout, animation, typography, widget, and design-token APIs.
- Evidence-scoped Material Design-inspired components.
- DAW/editor-oriented primitives and examples.
- SVG/ASE/design-tool import helpers and bounded code generation utilities.
- Linux runtime smoke coverage on both X11 and Wayland virtual desktops.
- Bounded Web and Android showcase evidence.

## What is not a blanket claim

- `1.0` API stability.
- Every Linux distro/compositor/GPU/packaging path.
- Windows/macOS/iOS runtime support before their own artifacts exist.
- Full browser matrix support.
- Full physical Android device/store support.
- Exact Illustrator parity for every document or live effect.
- Full CSS/Tailwind browser parity.
- Production support for every GPU/WGPU effect path without feature-specific validation.

## Release-owner checklist

Before broadening any support claim, record:

1. Platform, OS/runtime version, Rust target, renderer/backend, and build command.
2. Visible-render screenshots or equivalent logs.
3. Resize/focus/lifecycle behavior where applicable.
4. App stdout/stderr or platform logs.
5. Explicit boundaries for unsupported or untested environments.
