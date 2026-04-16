# Large Surfaces

For canvases wider or taller than a few thousand pixels — timelines, piano rolls, arrangement views — you need viewport culling. Without it, egui tessellates every shape every frame regardless of visibility.

---

## LargeCanvas

`LargeCanvas` handles pan, zoom, and scroll for a virtual canvas of arbitrary logical size. It gives your render callback a `ViewportCuller` so you only draw what's visible.

```rust
use egui_expressive::{LargeCanvas, ViewportCuller, PanZoom};

LargeCanvas::new(ui.id().with("timeline"), Vec2::new(50_000.0, 400.0))
    .zoom_range(0.1, 10.0)
    .scrollable(true)
    .show(ui, |ui, origin, pan_zoom, culler| {
        // Only draw what's in the viewport
        let visible_beats = culler.visible_cols(pixels_per_beat, total_beats);

        for beat in visible_beats {
            let screen_x = culler.to_screen(Pos2::new(beat as f32 * pixels_per_beat, 0.0)).x;
            ui.painter().line_segment(
                [Pos2::new(screen_x, rect.min.y), Pos2::new(screen_x, rect.max.y)],
                Stroke::new(1.0, Color32::from_gray(50)),
            );
        }
    });
```

---

## ViewportCuller

`ViewportCuller` is the coordinate transform and visibility test layer. You get one from `LargeCanvas::show`, but you can also create one manually.

```rust
use egui_expressive::ViewportCuller;

let culler = ViewportCuller::new(screen_rect, &pan_zoom, origin);

// Visibility test — skip off-screen items
if culler.is_visible(logical_rect) {
    let screen_rect = culler.rect_to_screen(logical_rect);
    // draw...
}

// Coordinate transforms
let screen_pos = culler.to_screen(logical_pos);
let logical_pos = culler.to_logical(screen_pos);

// Row/column ranges for grid-based content
let visible_rows = culler.visible_rows(row_height, total_rows); // Range<usize>
let visible_cols = culler.visible_cols(col_width, total_cols);  // Range<usize>

// The logical rect currently visible
let viewport = culler.logical_viewport(); // Rect in logical coordinates
```

---

## PanZoom

`PanZoom` stores the current pan offset and zoom scale. `LargeCanvas` manages it for you, but you can use it standalone for custom surfaces.

```rust
use egui_expressive::PanZoom;

let mut pan_zoom = PanZoom::new(); // offset=(0,0), scale=1.0

// Handle mouse pan (drag) and zoom (scroll/pinch)
pan_zoom.handle(ctx, id, &response, 0.1..=10.0, true /* zoom to cursor */);

// Convert between coordinate spaces
let screen = pan_zoom.to_screen(logical_pos, origin);
let logical = pan_zoom.to_logical(screen_pos, origin);
```

---

## Performance tips

- Use `culler.visible_rows()` / `visible_cols()` to get exact index ranges — don't iterate all items and test each one.
- For clips or regions, use `culler.is_visible(logical_rect)` before doing any work.
- Keep logical coordinates as `f32`. Precision issues appear beyond ~2 million pixels at scale 1.0.
- If you have thousands of identical shapes (e.g. grid lines), consider rendering them as a single `Shape::Mesh` instead of individual line segments.

---

## Example: step sequencer grid with culling

```rust
LargeCanvas::new(id, Vec2::new(steps as f32 * cell_w, rows as f32 * cell_h))
    .show(ui, |ui, origin, pan_zoom, culler| {
        let col_range = culler.visible_cols(cell_w, steps);
        let row_range = culler.visible_rows(cell_h, rows);

        for row in row_range {
            for col in col_range.clone() {
                let logical = Rect::from_min_size(
                    Pos2::new(col as f32 * cell_w, row as f32 * cell_h),
                    Vec2::new(cell_w - 1.0, cell_h - 1.0),
                );
                let screen = culler.rect_to_screen(logical);
                let active = grid[row][col];
                ui.painter().rect_filled(
                    screen,
                    2.0,
                    if active { Color32::from_rgb(100, 200, 100) } else { Color32::from_gray(30) },
                );
            }
        }
    });
```
