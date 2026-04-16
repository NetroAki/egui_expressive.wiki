# Typography System

The `typography` module provides a design-system-aware text rendering layer on top of egui's font system.

## TypeSpec

A complete text specification: size, weight, line height, letter spacing, color, font family.

```rust
use egui_expressive::TypeSpec;

let spec = TypeSpec::new(14.0)
    .weight(500)
    .letter_spacing(0.5)
    .color(Color32::WHITE)
    .line_height(1.4);

// Render text with this spec
render_text(ui.painter(), pos, "Hello", &spec);

// Or use as a widget
ui.add(TypeLabel::new("Hello", spec));
```

## TypeScale

12 named presets matching Material Design 3 type scale.

```rust
use egui_expressive::TypeScale;

// Load the current type scale
let scale = TypeScale::load(ctx);

// Use named presets
render_text(painter, pos, "Page Title", &scale.headline);
render_text(painter, pos, "Body copy", &scale.body_md);
render_text(painter, pos, "Caption", &scale.label_sm);
```

Presets: `display` (57px), `headline` (32px), `title_lg` (22px), `title_md` (16px), `title_sm` (14px), `body_lg` (16px), `body_md` (14px), `body_sm` (12px), `label_lg` (14px), `label_md` (12px), `label_sm` (11px), `mono` (13px).

## render_text

Renders text with full TypeSpec control, including letter spacing.

```rust
use egui_expressive::render_text;

let bounds = render_text(
    ui.painter(),
    pos,
    "Hello, world",
    &spec,
);
// bounds: Rect — the bounding box of the rendered text
```

## TypeLabel widget

```rust
use egui_expressive::TypeLabel;

ui.add(TypeLabel::new("Section Header", scale.title_md.clone()));
```
