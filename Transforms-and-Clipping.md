# Transforms and Clipping

## Transform2D

Apply 2D affine transforms to shapes — translate, rotate, scale, skew.

```rust
use egui_expressive::{Transform2D, transform_shape};

// Rotate a shape 45° around its center
let center = rect.center();
let t = Transform2D::rotate_around(45.0, center);
let rotated = transform_shape(shape, &t);
ui.painter().add(rotated);

// Compose transforms
let t = Transform2D::translate(100.0, 50.0)
    .then(Transform2D::scale(2.0, 2.0))
    .then(Transform2D::rotate(30.0));

// Apply to a point
let new_pos = t.apply(pos);
```

## Dashed strokes

```rust
use egui_expressive::{RichStroke, dashed_path};

let stroke = RichStroke::dashed(2.0, Color32::WHITE, 8.0, 4.0);
dashed_path(ui.painter(), &points, &stroke);

// Custom dash pattern
let stroke = RichStroke {
    width: 1.5,
    color: Color32::from_gray(120),
    dash: Some(DashPattern {
        dashes: vec![4.0, 2.0, 1.0, 2.0],  // dot-dash pattern
        offset: 0.0,
    }),
    cap: StrokeCap::Round,
    join: StrokeJoin::Round,
};
dashed_path(ui.painter(), &path_points, &stroke);
```

## Clipping to a rounded rect

```rust
use egui_expressive::clipped_rounded_rect;

// Clip content to a rounded rectangle
clipped_rounded_rect(ui, card_rect, 12.0, |ui| {
    // Content here is clipped to card_rect with 12px rounding
    ui.image(texture_id, card_rect.size());
});
```
