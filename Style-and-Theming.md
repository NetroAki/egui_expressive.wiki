# Style and Theming

## DesignTokens

`DesignTokens` is the central store for your design system — colors, spacing, and rounding. Store it once in egui's context at startup, then load it anywhere.

```rust
use egui_expressive::DesignTokens;

// At startup
DesignTokens::dark().store(ctx);

// Anywhere in your UI code
let tokens = DesignTokens::load(ctx);
let bg = tokens.surface.s800;
let accent = tokens.accent.active;
let gap = tokens.spacing.md; // 8.0
```

### SurfacePalette

A 13-stop grayscale scale from `s50` (near-white) to `s950` (near-black), with both dark and light presets.

```rust
let tokens = DesignTokens::dark();
let bg = tokens.surface.s900;   // very dark
let card = tokens.surface.s800; // slightly lighter
let border = tokens.surface.s600;
let text = tokens.surface.s100; // near-white

// Tailwind-style shade lookup
let color = tokens.surface.shade(800); // same as tokens.surface.s800
```

### AccentColors

Six semantic accent colors:

| Field | Intended use |
|-------|-------------|
| `glow` | Highlight rings, focus indicators |
| `active` | Active/selected state |
| `midi` | MIDI-related elements |
| `audio` | Audio/waveform elements |
| `warn` | Warnings |
| `danger` | Errors, destructive actions |

```rust
let tokens = DesignTokens::dark();
painter.rect_stroke(rect, 4.0, Stroke::new(2.0, tokens.accent.glow));
```

### SpacingScale

4-point grid: `xs=2`, `sm=4`, `md=8`, `lg=12`, `xl=16`, `xxl=24`.

```rust
ui.spacing_mut().item_spacing = Vec2::splat(tokens.spacing.md);
```

---

## VisualState\<T\>

Store a different value for each interaction state — inactive, hovered, pressed, selected, focused, disabled.

```rust
use egui_expressive::{VisualState, VisualVariant};

let bg = VisualState {
    inactive: Color32::from_gray(30),
    hovered:  Color32::from_gray(45),
    pressed:  Color32::from_gray(20),
    selected: Color32::from_rgb(60, 100, 160),
    focused:  Color32::from_gray(40),
    disabled: Color32::from_gray(20),
};

// Resolve for the current interaction
let variant = VisualVariant::from_response(&response, is_selected, is_disabled);
let color = bg.resolve(&response, is_selected, is_disabled);
```

### Animated resolution

```rust
use egui_expressive::style::VisualStateExt;

// Smoothly lerp between states over 120ms
let color: Color32 = bg.resolve_animated(ctx, id, &response, false, false, 0.12);
```

`Lerp` is implemented for `f32`, `Color32`, `Stroke`, `CornerRadius`, `Vec2`, and `Pos2`.

---

## TextStyles

```rust
use egui_expressive::{TextStyles, styled_text};

let styles = TextStyles::dark();

// Paint text with letter spacing
styled_text(
    ui.painter(),
    pos,
    "CHANNEL 1",
    &styles.label,
);
```

`TextStyles` has five named styles: `label`, `heading`, `mono`, `small`, `hint`.

---

## Scrollbar styling

```rust
use egui_expressive::apply_default_scrollbar_style;

// Apply thin dark scrollbars (4px, matches the mockup style)
apply_default_scrollbar_style(ctx);

// Or configure manually
use egui_expressive::apply_scrollbar_style;
apply_scrollbar_style(
    &mut ctx.style_mut().visuals,
    Color32::from_gray(20),  // track
    Color32::from_gray(60),  // thumb
    4.0,                     // width (set separately via ctx.style_mut)
);
```

---

## Opacity helpers

```rust
use egui_expressive::{with_alpha, fade_shapes};

// Multiply a color's alpha
let dimmed = with_alpha(Color32::WHITE, 0.4);

// Fade a batch of shapes (e.g. for disabled state)
let mut shapes = vec![shape1, shape2, shape3];
fade_shapes(&mut shapes, 0.4);
ui.painter().extend(shapes);

---

## WidgetTheme

`WidgetTheme` bundles all visual properties for a widget class — background, foreground, border, rounding — so you can swap entire looks without touching draw calls.

```rust
use egui_expressive::{WidgetTheme, VisualVariant};

// Derive from egui's built-in visuals
let theme = WidgetTheme::from_egui_visuals(ui.visuals());

// Resolve for current interaction state
let resolved = theme.resolve(response, false, false);
ui.painter().rect_filled(rect, resolved.rounding, resolved.bg);
ui.painter().rect_stroke(rect, resolved.rounding, resolved.border);
```

---

## TextStyle (enum)

`TextStyle` is a semantic text category. Use it with `TextStyles` to get a concrete `FontId`.

```rust
use egui_expressive::{TextStyle, TextStyles, styled_text};

let styles = TextStyles::dark();

// Get a FontId for a semantic role
let heading_font = styles.heading.font_id.clone();
let body_font    = styles.label.font_id.clone();

// Paint styled text with optional letter spacing
styled_text(ui.painter(), pos, "Hello", &styles.heading);
```

Available styles on `TextStyles`: `label`, `heading`, `mono`, `small`, `hint`.
```
