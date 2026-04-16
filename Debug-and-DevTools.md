# Debug and DevTools

## DebugOverlay

Visualize widget rects, interaction zones, and state — without scattering `dbg!()` calls everywhere. Only active when the `debug` feature is enabled (on by default).

```rust
use egui_expressive::debug::DebugOverlay;

let overlay = DebugOverlay::default();

// Accumulate rects to draw
overlay.rect(ctx, widget_rect, "my_widget");

// Annotate a Response
overlay.response(ctx, &response, "knob");

// Flush all accumulated overlays at end of frame
overlay.show_all(ctx);
```

### Free functions

```rust
use egui_expressive::{debug_label, debug_interaction};

// Draw a text label on the debug layer
debug_label(ctx, pos, "cursor here");

// Draw a response rect with interaction flags
debug_interaction(ctx, &response, "fader");
// Shows: rect outline + "hovered/pressed/dragged/focused" text
```

---

## DevToolsPanel

A floating panel that lets you tweak design values live and export the result as Rust constants. **No-ops in release builds** (`#[cfg(not(debug_assertions))]`).

### Register properties

Use the macros to register properties with defaults. Registration is idempotent — the first call sets the default, subsequent calls are ignored.

```rust
use egui_expressive::{prop_color, prop_float, prop_bool, prop_rounding, prop_vec2};

// In your widget's paint code:
let bg = prop_color!(ctx, "panel", "background", Color32::from_gray(25));
let radius = prop_float!(ctx, "panel", "rounding", 6.0, 0.0, 32.0);
let show_border = prop_bool!(ctx, "panel", "show_border", true);
```

### Show the panel

```rust
use egui_expressive::DevToolsPanel;

// In your update() function (debug builds only):
DevToolsPanel::show(ctx);
```

The panel shows all registered properties grouped by their group name, with inline editors (color picker, slider, checkbox).

### Export to Rust

Click "Copy as Rust" in the panel to copy all current values as Rust constants:

```rust
// Output example:
pub const PANEL_BACKGROUND: egui::Color32 = egui::Color32::from_rgba_unmultiplied(30, 30, 35, 255);
pub const PANEL_ROUNDING: f32 = 8.0;
pub const PANEL_SHOW_BORDER: bool = true;
```

### Read values programmatically

```rust
use egui_expressive::{PropRegistry, PropValue};

let reg = PropRegistry::get(ctx);
let guard = reg.lock().unwrap();

if let Some(val) = guard.color("panel", "background") {
    // val: Color32
}
if let Some(val) = guard.float("panel", "rounding") {
    // val: f32
}
```
