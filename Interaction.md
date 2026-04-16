# Interaction

## DragDelta

Tracks drag with accumulated total, EMA-smoothed velocity, and optional axis constraint.

```rust
use egui_expressive::{DragDelta, DragAxis};

let response = ui.allocate_rect(rect, Sense::drag());
let drag = DragDelta::from_response(ctx, id, &response, DragAxis::Y);

if drag.started {
    // drag just began this frame
}

// delta: movement this frame (axis-constrained)
// total: accumulated since drag started
// velocity: EMA-smoothed pixels/frame
let delta = drag.delta;
let total = drag.total;

// Scale by sensitivity
let drag = drag.scaled(0.5);
```

`DragAxis`: `X`, `Y`, `Free`.

---

## drag_to_value_delta

Converts pixel drag to a value delta, with Shift key for fine control.

```rust
use egui_expressive::interaction::drag_to_value_delta;

let delta = drag_to_value_delta(
    drag.delta.y,
    -60.0..=6.0,   // value range
    200.0,          // pixels per full range
    &ctx.input(|i| i.modifiers),
);
*value = (*value + delta).clamp(-60.0, 6.0);
```

Shift key reduces sensitivity by 10×.

---

## PanZoom

Pan and zoom state for a viewport. Handles mouse drag (pan) and scroll/pinch (zoom).

```rust
use egui_expressive::PanZoom;

// In your app state:
pan_zoom: PanZoom::new()

// In update():
let response = ui.allocate_rect(rect, Sense::click_and_drag());
self.pan_zoom.handle(
    ctx,
    id,
    &response,
    0.1..=10.0,  // zoom range
    true,         // zoom to cursor position
);

// Convert coordinates
let screen = self.pan_zoom.to_screen(logical_pos, rect.min);
let logical = self.pan_zoom.to_logical(screen_pos, rect.min);
```

---

## key_pressed

Check for a key press with exact modifier matching.

```rust
use egui_expressive::interaction::key_pressed;

if key_pressed(ctx, egui::Key::Space, egui::Modifiers::NONE) {
    self.toggle_playback();
}

if key_pressed(ctx, egui::Key::Z, egui::Modifiers::COMMAND) {
    self.undo();
}
```
