# Blur Effects

The `blur` module provides soft shadow, glow, and image blur approximations that work within egui's immediate-mode painting model.

---

## BlurQuality

Controls the number of sample passes used for blur approximation.

```rust
use egui_expressive::BlurQuality;

let fast     = BlurQuality::Fast;   // 6 samples — fastest, slight banding
let balanced = BlurQuality::Medium; // 12 samples — good default
let crisp    = BlurQuality::High;   // 24 samples — smoothest
```

---

## soft_shadow

Paints a soft drop-shadow beneath a rectangle using Gaussian-weighted alpha falloff.

```rust
use egui_expressive::{soft_shadow, ShadowOffset};

let shapes = soft_shadow(
    rect,
    Color32::from_black_alpha(80),
    ShadowOffset::drop(0.0, 4.0),
    12.0,  // blur radius
    BlurQuality::Medium,
);
ui.painter().extend(shapes);
```

---

## soft_inner_shadow

Paints an inset shadow inside a rectangle — useful for wells, inset panels, and pressed states.

```rust
use egui_expressive::soft_inner_shadow;

let shapes = soft_inner_shadow(rect, Color32::from_black_alpha(80), 6.0);
ui.painter().extend(shapes);
```

---

## soft_glow

Paints an outer glow (bloom) around a rectangle.

```rust
use egui_expressive::soft_glow;

let shapes = soft_glow(rect, Color32::from_rgb(80, 140, 255), 16.0);
ui.painter().extend(shapes);
```

---

## blur_image

Applies a separable box-blur to a `ColorImage`, returning a new blurred image. Useful for pre-blurring textures offline.

```rust
use egui_expressive::{blur_image, BlurQuality};

let source: egui::ColorImage = /* load image */;
let blurred = blur_image(&source, 8.0); // radius in pixels
// Upload `blurred` as a texture via ctx.load_texture(...)
```

---

## blurred_image_shape

Uploads a blurred image as a texture and returns a `Shape::Image` ready to paint. Combines `blur_image` + texture upload in one call.

```rust
use egui_expressive::blurred_image_shape;

let (shape, _handle) = blurred_image_shape(ctx, &source_image, 12.0, rect);
ui.painter().add(shape);
// Keep `_handle` alive as long as the texture is needed
```

---

## Combining effects

```rust
use egui_expressive::{soft_shadow, soft_inner_shadow, soft_glow, ShadowOffset, BlurQuality};

fn fancy_panel(ui: &mut egui::Ui) {
    let rect = ui.available_rect_before_wrap().shrink(20.0);
    let p = ui.painter();

    // Outer drop shadow
    p.extend(soft_shadow(rect, Color32::from_black_alpha(50), ShadowOffset::drop(0.0, 4.0), 16.0, BlurQuality::Medium));
    // Fill
    p.rect_filled(rect, 10.0, Color32::from_gray(40));
    // Inner shadow at top
    p.extend(soft_inner_shadow(rect, Color32::from_black_alpha(60), 4.0));
    // Subtle glow
    p.extend(soft_glow(rect, Color32::from_white_alpha(15), 8.0));
}
```