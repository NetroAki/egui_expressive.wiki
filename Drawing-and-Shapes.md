# Drawing and Shapes

## LayeredPainter

egui draws everything on a single layer by default. `LayeredPainter` gives you named layers backed by egui's `Order` system, so you can paint backgrounds, content, and overlays without fighting z-order.

```rust
use egui_expressive::LayeredPainter;

let lp = LayeredPainter::from_ui(ui);

// Paint on specific layers
lp.background().rect_filled(rect, 4.0, Color32::from_gray(20));
lp.main().circle_filled(center, radius, Color32::WHITE);
lp.foreground().rect_stroke(rect, 4.0, Stroke::new(1.0, Color32::from_gray(80)));
```

Available layers: `background()`, `main()`, `foreground()`, `tooltip()`, `layer(name: &str)`, `clipped(rect)`.

---

## ShapeBuilder

Fluent builders that produce `egui::Shape` values. All builders call `.build()` to get the final shape, which you can pass to any egui `Painter`.

```rust
use egui_expressive::ShapeBuilder;

// Rectangle with fill and stroke
let shape = ShapeBuilder::rect(rect)
    .fill(Color32::from_rgb(30, 30, 40))
    .stroke(Stroke::new(1.0, Color32::from_gray(60)))
    .rounding(6.0)
    .build();

ui.painter().add(shape);

// Circle
let shape = ShapeBuilder::circle(center, 12.0)
    .fill(Color32::from_rgb(100, 200, 100))
    .build();

// Path (closed polygon)
let shape = ShapeBuilder::path(vec![p1, p2, p3])
    .closed()
    .fill(Color32::from_rgba_unmultiplied(255, 100, 0, 80))
    .build();

// Line segment
let shape = ShapeBuilder::line(start, end, Stroke::new(2.0, Color32::WHITE));

// Diamond (rotated square)
let shape = ShapeBuilder::diamond(center, 8.0, Color32::YELLOW, Stroke::NONE);
```

---

## Shadows

egui has no native box-shadow. These helpers approximate it with layered semi-transparent rects using Gaussian alpha falloff.

```rust
use egui_expressive::{box_shadow, glow, inner_shadow, soft_shadow, ShadowOffset};

// Drop shadow (like CSS box-shadow)
let shapes = box_shadow(
    rect,
    Color32::from_black_alpha(120),
    12.0,  // blur radius
    0.0,   // spread
    ShadowOffset::drop(0.0, 4.0),
);
ui.painter().extend(shapes);

// Glow (symmetric shadow, no offset)
let shapes = glow(rect, Color32::from_rgb(100, 180, 255), 8.0);
ui.painter().extend(shapes);

// Inset shadow
let shapes = inner_shadow(rect, Color32::from_black_alpha(80), 6.0);
ui.painter().extend(shapes);

// Higher quality Gaussian-weighted shadow (from blur module)
use egui_expressive::soft_shadow;
let shapes = soft_shadow(rect, Color32::from_black_alpha(100), 16.0, ShadowOffset::drop(0.0, 4.0));
ui.painter().extend(shapes);
```

---

## Gradients

Gradients are rendered as `egui::Shape::Mesh` with interpolated vertex colors.

```rust
use egui_expressive::{linear_gradient_rect, gradient_rect, GradientDir};

// Two-stop gradient
let shape = gradient_rect(
    rect,
    Color32::from_rgb(20, 20, 30),
    Color32::from_rgb(40, 40, 60),
    GradientDir::TopToBottom,
);
ui.painter().add(shape);

// Multi-stop gradient
let shape = linear_gradient_rect(
    rect,
    &[
        (0.0, Color32::from_rgb(255, 0, 0)),
        (0.5, Color32::from_rgb(0, 255, 0)),
        (1.0, Color32::from_rgb(0, 0, 255)),
    ],
    GradientDir::LeftToRight,
);
ui.painter().add(shape);
```

`GradientDir` variants: `TopToBottom`, `BottomToTop`, `LeftToRight`, `RightToLeft`.

---

## Icons

Built-in path-based icons for common transport controls, plus a helper for icon fonts.

```rust
use egui_expressive::{icon, icon_play, icon_stop, icon_record, icon_loop};

// Path-based built-in icons (no font required)
ui.painter().extend(icon_play(center, size, color));
ui.painter().extend(icon_stop(center, size, color));
ui.painter().extend(icon_record(center, size, color));
ui.painter().extend(icon_loop(center, size, color));

// Render a glyph from an icon font (font must be loaded into egui)
icon(ui.painter(), pos, '\u{E037}', 20.0, Color32::WHITE); // play_arrow in Material Icons
```

To use Material Symbols, load the font into egui at startup:

```rust
let mut fonts = egui::FontDefinitions::default();
fonts.font_data.insert(
    "material_symbols".to_owned(),
    egui::FontData::from_static(include_bytes!("../assets/MaterialSymbolsOutlined.ttf")),
);
fonts.families.entry(egui::FontFamily::Name("icons".into()))
    .or_default()
    .push("material_symbols".to_owned());
ctx.set_fonts(fonts);
```

---

## Radial Gradients

Radial gradients are rendered as triangle-fan meshes.

```rust
use egui_expressive::{radial_gradient, radial_gradient_rect};

// Circular radial gradient (center → edge)
let shape = radial_gradient(
    center,
    radius,
    Color32::from_rgb(255, 200, 50),  // inner color
    Color32::TRANSPARENT,              // outer color
    32,                                // segments (higher = smoother)
);
ui.painter().add(shape);

// Elliptical, fitted to a rect
let shape = radial_gradient_rect(
    rect,
    Color32::from_rgba_unmultiplied(255, 255, 255, 40),
    Color32::TRANSPARENT,
    24,
);
ui.painter().add(shape);
```

---

## Texture Overlays

Procedural overlays for retro or stylized rendering.

```rust
use egui_expressive::{scan_lines, dot_matrix, vignette};

// CRT scan-line overlay
let shapes = scan_lines(rect, 2.0, 0.15);  // line_height, alpha
ui.painter().extend(shapes);

// Halftone dot matrix
let shapes = dot_matrix(rect, 6.0, 1.5, Color32::from_black_alpha(40));
ui.painter().extend(shapes);

// Edge vignette (darkens corners)
let shape = vignette(rect, Color32::BLACK, 0.6);  // color, strength 0..1
ui.painter().add(shape);

---

## ShadowOffset

`ShadowOffset` specifies the x/y displacement for shadow functions like `box_shadow` and `soft_shadow`.

```rust
use egui_expressive::{box_shadow, ShadowOffset};

// Drop shadow (down-right)
let offset = ShadowOffset::drop(2.0, 4.0);

// No offset (symmetric glow)
let offset = ShadowOffset::zero();

// Custom
let offset = ShadowOffset::new(0.0, 8.0);

let shapes = box_shadow(rect, Color32::from_black_alpha(80), 12.0, 0.0, offset);
ui.painter().extend(shapes);
```
```
