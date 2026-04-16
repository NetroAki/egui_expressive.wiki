# Flex Layout

The `layout` module provides a CSS Flexbox-inspired layout system via `FlexContainer` and convenience macros.

## FlexContainer

```rust
use egui_expressive::{FlexContainer, FlexSize, FlexAlign, FlexJustify};

// Horizontal row
FlexContainer::row(ui)
    .gap(8.0)
    .padding(12.0)
    .align(FlexAlign::Center)
    .justify(FlexJustify::SpaceBetween)
    .bg(Color32::from_gray(30))
    .rounding(8.0)
    .show(ui, |ui| {
        ui.label("Left");
        ui.label("Right");
    });

// Vertical column
FlexContainer::column(ui)
    .gap(4.0)
    .width(FlexSize::Fill)
    .height(FlexSize::Fixed(200.0))
    .show(ui, |ui| {
        ui.label("Item 1");
        ui.label("Item 2");
    });
```

## FlexSize

| Variant | Description |
|---------|-------------|
| `Hug` | Shrink to content size |
| `Fill` | Expand to fill available space |
| `Fixed(f32)` | Exact pixel size |
| `Min(f32)` | At least this size, can grow |
| `Max(f32)` | At most this size, can shrink |
| `Clamp(f32, f32)` | Between min and max |
| `Fraction(f32)` | Proportion of parent (0.0–1.0) |

## flex_row! and flex_col! macros

```rust
use egui_expressive::{flex_row, flex_col};

flex_row!(ui, gap: 8.0, {
    ui.label("A");
    ui.label("B");
    ui.label("C");
});

flex_col!(ui, gap: 4.0, padding: 12.0, {
    ui.heading("Title");
    ui.label("Body text");
});
```

## aspect_ratio_fit

Allocate space maintaining an aspect ratio:

```rust
use egui_expressive::aspect_ratio_fit;

// 16:9 video area
let rect = aspect_ratio_fit(ui, 16.0 / 9.0);
ui.painter().rect_filled(rect, 0.0, Color32::BLACK);
```
