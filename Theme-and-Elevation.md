# Theme and Elevation

The `theme` module provides a runtime semantic color system and elevation model, separate from the design-token system in `style`.

## SemanticColors

15 semantic color roles covering the full UI surface hierarchy.

```rust
use egui_expressive::{Theme, SemanticColors};

// Load the current theme
let theme = Theme::load(ctx);
let colors = &theme.colors;

// Use semantic colors
painter.rect_filled(rect, 8.0, colors.surface);
painter.rect_filled(card_rect, 8.0, colors.surface_container);
painter.text(pos, Align2::LEFT_TOP, "Hello", font, colors.on_surface);
```

## Theme

```rust
use egui_expressive::Theme;

// Set up dark theme at startup
Theme::dark().store(ctx);

// Toggle between dark and light
if ui.button("Toggle theme").clicked() {
    Theme::toggle(ctx);
}

// Load anywhere
let theme = Theme::load(ctx);
let is_dark = theme.is_dark;
```

## Elevation

M3-style elevation via tonal color overlays (not shadows).

```rust
use egui_expressive::Elevation;

// Apply elevation to a panel
Elevation::Level2.apply(
    ui.painter(),
    panel_rect,
    8.0,  // rounding
    theme.colors.surface,
);
```

Levels: `Level0` (flat) through `Level5` (highest).

## Border

Semantic border strokes.

```rust
use egui_expressive::Border;

let stroke = Border::default_border(ctx);
let focus_stroke = Border::focus(ctx);
let danger_stroke = Border::danger(ctx);

border_rect(ui.painter(), rect, 6.0, stroke);
```
