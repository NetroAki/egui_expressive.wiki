# Layout Macros

## Stack macros

`vstack!`, `hstack!`, and `zstack!` are thin wrappers around egui's layout system. They reduce the boilerplate of setting spacing, padding, and background before a layout block.

### vstack!

```rust
use egui_expressive::vstack;

// Basic vertical stack
vstack!(ui, {
    ui.label("Line 1");
    ui.label("Line 2");
});

// With gap between items
vstack!(ui, gap: 8.0, {
    ui.label("Line 1");
    ui.label("Line 2");
});

// With padding
vstack!(ui, padding: 12.0, {
    ui.label("Padded content");
});

// With background and rounding
vstack!(ui, gap: 8.0, bg: Color32::from_gray(25), rounding: 6.0, {
    ui.label("Card content");
});
```

### hstack!

Same options as `vstack!`, lays out children horizontally.

```rust
use egui_expressive::hstack;

hstack!(ui, gap: 4.0, {
    ui.add(TransportButton::new(TransportKind::Play, &mut playing));
    ui.add(TransportButton::new(TransportKind::Stop, &mut playing));
    ui.add(TransportButton::new(TransportKind::Record, &mut recording));
});
```

### zstack!

Overlapping children. All children are placed at the same position.

```rust
use egui_expressive::zstack;

zstack!(ui, size: Vec2::new(200.0, 100.0), {
    // Background layer
    ui.painter().rect_filled(ui.available_rect_before_wrap(), 8.0, Color32::from_gray(20));
    // Content on top
    ui.label("Overlay text");
});
```

### spacer! and divider!

```rust
use egui_expressive::{spacer, divider};

hstack!(ui, {
    ui.label("Left");
    spacer!(ui);          // flexible space
    ui.label("Right");
});

vstack!(ui, {
    ui.label("Section A");
    divider!(ui);         // horizontal rule
    ui.label("Section B");
    divider!(ui, Color32::from_gray(60));  // custom color
});
```

---

## Tw style builder

`Tw` is a style bag with Tailwind-style utility methods. It applies padding, background, rounding, and layout direction to a region of UI.

```rust
use egui_expressive::Tw;

Tw::new()
    .p(16.0)
    .bg(Color32::from_gray(25))
    .rounded_lg()
    .flex_row()
    .gap(8.0)
    .items_center()
    .show(ui, |ui| {
        ui.label("Content");
    });
```

### Spacing methods

| Method | Tailwind equivalent | Value |
|--------|--------------------|----|
| `.p(n)` | `p-*` | All sides |
| `.px(n)` | `px-*` | Left + right |
| `.py(n)` | `py-*` | Top + bottom |
| `.pt(n)` / `.pb(n)` / `.pl(n)` / `.pr(n)` | `pt-*` etc. | Individual sides |
| `.gap(n)` | `gap-*` | Item spacing |
| `.m(n)` | `m-*` | Margin |

### Color methods

```rust
Tw::new().bg(Color32::from_gray(30)).text_color(Color32::WHITE)
```

### Layout methods

```rust
Tw::new().flex_row().items_center().justify_center()
Tw::new().flex_col().items_start()
```

### Sizing

```rust
Tw::new().w(200.0).h(100.0)
Tw::new().w_full().h_full()
Tw::new().min_w(100.0).max_w(400.0)
```

### Rounding

```rust
Tw::new().rounded_sm()   // 2px
Tw::new().rounded_md()   // 4px
Tw::new().rounded_lg()   // 8px
Tw::new().rounded_xl()   // 12px
Tw::new().rounded_full() // pill shape
```

### SwiftUI aliases

`Tw` also has SwiftUI-style method names as aliases:

```rust
Tw::new()
    .padding(16.0)
    .background(Color32::from_gray(25))
    .corner_radius(8.0)
    .show(ui, |ui| { /* ... */ });
```

### Spacing constants

```rust
use egui_expressive::{TW_1, TW_2, TW_4, TW_8, TW_16};
// TW_1=4, TW_2=8, TW_4=16, TW_8=32, TW_16=64 (4px base scale)
```

---

## Helper functions

```rust
use egui_expressive::{auto_layout, styled_frame, hrule, vrule};

// Apply gap + padding to a Ui
auto_layout(ui, 8.0, 12.0);

// Create a styled Frame
let frame = styled_frame(
    Color32::from_gray(25),
    6.0,   // rounding
    12.0,  // padding
    Stroke::new(1.0, Color32::from_gray(50)),
);
frame.show(ui, |ui| { /* ... */ });

// Divider lines
hrule(ui, Color32::from_gray(50), 1.0);
vrule(ui, Color32::from_gray(50), 1.0);

---

## Tailwind Helper Types

These types are used by `Tw` builder methods. You rarely construct them directly.

### Edges

Per-side values for padding and margin.

```rust
use egui_expressive::Edges;

let uniform  = Edges::all(8.0);
let vertical = Edges::symmetric_v(4.0);   // top + bottom
let horiz    = Edges::symmetric_h(16.0);  // left + right
```

### Size

Flexible sizing values.

```rust
use egui_expressive::{Tw, Size};

Tw::new()
    .w(Size::Full)      // 100% of parent
    .h(Size::Px(48.0)); // fixed 48px
```

### Direction, Align, Justify

```rust
use egui_expressive::{Tw, Direction, Align, Justify};

Tw::new()
    .direction(Direction::Horizontal)
    .align_items(Align::Center)
    .justify_content(Justify::Between);
```

### FontWeight

```rust
use egui_expressive::{Tw, FontWeight};

Tw::new().font_weight(FontWeight::Bold);
```
```
