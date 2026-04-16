# Cookbook

Common patterns assembled from the library's building blocks.

---

## DAW channel strip

A complete mixer channel with knob, fader, meter, and mute/solo.

```rust
use egui_expressive::{ChannelStrip, DotState, hstack};

struct Channel {
    name: String,
    color: Color32,
    volume: f64,
    pan: f64,
    mute: DotState,
    solo: DotState,
    meter_l: f32,
    meter_r: f32,
}

// In update():
hstack!(ui, gap: 2.0, {
    for (i, ch) in self.channels.iter_mut().enumerate() {
        ui.add(
            ChannelStrip::new(
                ui.id().with(i),
                &mut ch.volume,
                &mut ch.pan,
                &mut ch.mute,
                &mut ch.solo,
            )
            .name(&ch.name)
            .color(ch.color)
            .stereo_meter(ch.meter_l, ch.meter_r)
            .index(i + 1)
            .width(52.0),
        );
    }
});
```

---

## Step sequencer

```rust
use egui_expressive::{StepGrid, Knob, hstack, vstack};

struct Sequencer {
    steps: Vec<Vec<bool>>,  // [row][step]
    bpm: f64,
    current_step: usize,
}

// In update():
vstack!(ui, gap: 8.0, {
    hstack!(ui, gap: 16.0, {
        ui.add(Knob::new(&mut self.bpm, 60.0..=200.0).label("BPM").size(40.0));
    });

    ui.add(
        StepGrid::new(&mut self.steps, 4, 16)
            .cell_size(Vec2::new(22.0, 22.0))
            .active_col(self.current_step)
            .row_colors(vec![
                Color32::from_rgb(100, 200, 100),
                Color32::from_rgb(100, 150, 255),
                Color32::from_rgb(255, 180, 50),
                Color32::from_rgb(200, 100, 100),
            ]),
    );
});
```

---

## Timeline with clips

```rust
use egui_expressive::{LargeCanvas, Ruler, TimelineClip, ClipKind, ResizableSplit, SplitAxis};

// In update():
ResizableSplit::new(id.with("split"), SplitAxis::Horizontal)
    .initial_fraction(0.15)
    .min_size(80.0)
    .show(ui,
        |left| {
            // Track headers
            for track in &self.tracks {
                left.label(&track.name);
            }
        },
        |right| {
            // Ruler
            right.add(
                Ruler::new(&self.pan_zoom, 4)
                    .playhead(self.playhead)
                    .loop_region(self.loop_start, self.loop_end),
            );

            // Clip canvas
            LargeCanvas::new(id.with("canvas"), Vec2::new(50_000.0, lane_h * tracks.len() as f32))
                .zoom_range(0.05, 20.0)
                .show(right, |ui, origin, pan_zoom, culler| {
                    for (row, track) in self.tracks.iter_mut().enumerate() {
                        for clip in &mut track.clips {
                            if culler.is_visible(clip.logical_rect()) {
                                ui.add(
                                    TimelineClip::new(clip.id, &mut clip.start, &mut clip.length)
                                        .kind(ClipKind::Audio)
                                        .label(&clip.name)
                                        .height(lane_h - 2.0)
                                        .pixels_per_unit(pixels_per_beat)
                                        .pan_zoom(&pan_zoom, origin),
                                );
                            }
                        }
                    }
                });
        },
    );
```

---

## Animated button with hover glow

```rust
use egui_expressive::{transition_f32, Transition, glow, with_alpha, ShadowOffset};

let response = ui.allocate_rect(rect, Sense::click());

let hover_t = transition_f32(
    ctx,
    response.id.with("hover"),
    if response.hovered() { 1.0 } else { 0.0 },
    &Transition::hover(),
    0.0,
);

// Background
let bg = Color32::from_gray((25.0 + hover_t * 10.0) as u8);
ui.painter().rect_filled(rect, 6.0, bg);

// Glow on hover
if hover_t > 0.0 {
    let glow_color = with_alpha(Color32::from_rgb(100, 180, 255), hover_t * 0.3);
    ui.painter().extend(glow(rect, glow_color, 8.0));
}

// Label
ui.painter().text(rect.center(), Align2::CENTER_CENTER, "Click me", font_id, Color32::WHITE);

response
```

---

## Custom knob from scratch

If the built-in `Knob` styles don't fit, here's the pattern for a fully custom rotary control:

```rust
use egui_expressive::{DragDelta, DragAxis, interaction::drag_to_value_delta};
use std::f32::consts::PI;

let response = ui.allocate_rect(rect, Sense::click_and_drag());
let drag = DragDelta::from_response(ctx, response.id, &response, DragAxis::Y);

if drag.delta.length() > 0.0 {
    let delta = drag_to_value_delta(drag.delta.y, range.clone(), 200.0, &ctx.input(|i| i.modifiers));
    *value = (*value + delta).clamp(*range.start(), *range.end());
}

if response.double_clicked() {
    *value = default;
}

// Paint
let center = rect.center();
let radius = rect.width() * 0.45;
let t = (*value - range.start()) / (range.end() - range.start());
let angle = PI * 0.75 + t as f32 * PI * 1.5; // 270° sweep

// Track arc
// ... (use ShapeBuilder::path or painter.add(Shape::Path(...)))

// Indicator line
let tip = center + Vec2::new(angle.cos(), angle.sin()) * radius * 0.7;
ui.painter().line_segment([center, tip], Stroke::new(2.0, Color32::WHITE));
```

---

## M3 settings screen

```rust
use egui_expressive::{M3Theme, M3TopAppBar, M3TopAppBarVariant, M3ListItem, M3Switch, M3Divider, vstack};

M3Theme::dark().store(ctx); // once at startup

egui::CentralPanel::default().show(ctx, |ui| {
    M3TopAppBar::new("Settings", M3TopAppBarVariant::Small)
        .navigation_icon("arrow_back")
        .show(ui);

    vstack!(ui, gap: 0.0, {
        ui.add(M3ListItem::new("Dark mode").trailing(|ui| {
            ui.add(M3Switch::new(&mut self.dark_mode));
        }));
        ui.add(M3Divider::horizontal().inset(16.0));
        ui.add(M3ListItem::new("Notifications").trailing(|ui| {
            ui.add(M3Switch::new(&mut self.notifications));
        }));
        ui.add(M3Divider::horizontal().inset(16.0));
        ui.add(M3ListItem::new("About").supporting_text("v0.1.0").trailing_icon("chevron_right"));
    });
});
```
