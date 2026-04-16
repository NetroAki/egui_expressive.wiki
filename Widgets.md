# Widgets

All widgets implement `egui::Widget` and are added with `ui.add(...)`.

---

## Knob

Rotary control for continuous values. Drag vertically to change, hold Shift for fine control, double-click to reset.

```rust
use egui_expressive::{Knob, KnobStyle, KnobSize};

ui.add(
    Knob::new(&mut self.gain, -60.0..=6.0)
        .size(48.0)
        .label("GAIN")
        .default_value(0.0)
        .style(KnobStyle::Default),
);
```

**Styles:** `Default` (arc track), `Flat` (filled circle), `Ring` (thin outline), `Notched` (tick marks)  
**Size presets:** `KnobSize::Xs` (24px), `Sm` (32px), `Md` (48px), `Lg` (64px)

```rust
Knob::new(&mut val, 0.0..=1.0).preset_size(KnobSize::Sm)
```

---

## Fader

Linear slider with optional integrated VU meter.

```rust
use egui_expressive::{Fader, Orientation};

// Basic vertical fader
ui.add(Fader::new(&mut self.volume, 0.0..=1.0));

// With stereo meter
ui.add(
    Fader::new(&mut self.volume, 0.0..=1.0)
        .size(Vec2::new(32.0, 120.0))
        .orientation(Orientation::Vertical)
        .stereo_meter(self.meter_l, self.meter_r)
        .meter_segmented(true)
        .label("CH 1"),
);
```

---

## Meter

Standalone level meter. Green → yellow → red with optional peak hold line.

```rust
use egui_expressive::{Meter, Orientation};

ui.add(
    Meter::new(self.level)          // 0.0..=1.0
        .peak(self.peak)
        .size(Vec2::new(8.0, 80.0))
        .orientation(Orientation::Vertical)
        .segments(12)
        .clip_threshold(0.9),
);
```

---

## StepGrid

Boolean step sequencer grid. Click to toggle, drag to paint.

```rust
use egui_expressive::StepGrid;

// steps: Vec<Vec<bool>> — [row][col]
ui.add(
    StepGrid::new(&mut self.steps, 4, 16)
        .cell_size(Vec2::new(20.0, 20.0))
        .active_col(self.current_step)
        .row_colors(vec![
            Color32::from_rgb(100, 200, 100),
            Color32::from_rgb(100, 150, 255),
            Color32::from_rgb(255, 180, 50),
            Color32::from_rgb(200, 100, 100),
        ]),
);
```

---

## ChannelStrip

Composite mixer channel: color bar, name, mute/solo dots, pan knob, fader with meter, dB readout.

```rust
use egui_expressive::{ChannelStrip, DotState};

ui.add(
    ChannelStrip::new(
        ui.id().with(i),
        &mut self.volume,
        &mut self.pan,
        &mut self.mute_state,
        &mut self.solo_state,
    )
    .name("KICK")
    .color(Color32::from_rgb(80, 160, 255))
    .meter_level(self.meter)
    .stereo_meter(self.meter_l, self.meter_r)
    .index(1)
    .width(48.0),
);
```

`DotState` has five states: `On`, `Muted`, `Solo`, `SoloMuted`, `Off`.

---

## TimelineClip

Draggable, resizable clip for timeline/playlist views. Use inside a `LargeCanvas`.

```rust
use egui_expressive::{TimelineClip, ClipKind};

ui.add(
    TimelineClip::new(clip_id, &mut clip.start, &mut clip.length)
        .kind(ClipKind::Audio)
        .label(&clip.name)
        .height(lane_height)
        .pixels_per_unit(pixels_per_beat)
        .pan_zoom(&pan_zoom, canvas_origin),
);
```

`ClipKind`: `Pattern` (green), `Audio` (purple), `Automation` (blue).

---

## Ruler

Timeline header with bar/beat markers, playhead, and loop region.

```rust
use egui_expressive::Ruler;

ui.add(
    Ruler::new(&pan_zoom, 4)  // 4 beats per bar
        .playhead(self.playhead_beat)
        .loop_region(self.loop_start, self.loop_end)
        .height(24.0),
);
```

---

## Waveform

Renders audio sample data as a filled waveform shape.

```rust
use egui_expressive::Waveform;

// Paint into an existing rect (no space allocation)
Waveform::new(&self.samples)
    .color(Color32::from_rgb(100, 200, 100))
    .filled(true)
    .paint(ui.painter(), rect);

// Or allocate space and render
ui.add(Waveform::new(&self.samples).color(Color32::WHITE).show(ui, Vec2::new(200.0, 60.0)));
```

---

## ResizableSplit

Two-pane layout with a draggable divider.

```rust
use egui_expressive::{ResizableSplit, SplitAxis};

ResizableSplit::new(ui.id().with("main_split"), SplitAxis::Horizontal)
    .initial_fraction(0.25)
    .min_size(120.0)
    .show(ui, |left_ui| {
        // browser panel
    }, |right_ui| {
        // main content
    });
```

---

## TabBar

```rust
use egui_expressive::TabBar;

let active = TabBar::new(ui.id().with("tabs"), &mut self.active_tab)
    .tab("Files")
    .tab("Plugins")
    .tab("Samples")
    .height(32.0)
    .show(ui);
```

---

## TreeView

Collapsible tree with expand/collapse arrows and optional icons.

```rust
use egui_expressive::{TreeView, TreeNode};

TreeView::new(ui.id().with("browser"))
    .node(
        TreeNode::new("Drums")
            .icon('📁')
            .child(TreeNode::new("kick.wav"))
            .child(TreeNode::new("snare.wav")),
    )
    .node(TreeNode::new("Synths"))
    .row_height(22.0)
    .show(ui);
```

---

## ToggleDot

Small colored dot for mute/solo states.

```rust
use egui_expressive::{ToggleDot, DotState};

ui.add(ToggleDot::new(id.with("mute"), &mut self.mute_state).size(10.0));
```

---

## TransportButton

Play/stop/record/loop buttons with icon rendering.

```rust
use egui_expressive::{TransportButton, TransportKind};

ui.add(TransportButton::new(TransportKind::Play, &mut self.playing).size(28.0));
ui.add(TransportButton::new(TransportKind::Stop, &mut self.playing).size(28.0));
ui.add(TransportButton::new(TransportKind::Record, &mut self.recording).size(28.0));
```

---

## ContextMenuBuilder

```rust
use egui_expressive::ContextMenuBuilder;

response.context_menu(|ui| {
    ContextMenuBuilder::new()
        .action("Rename", Some("F2"), || { /* ... */ })
        .action("Duplicate", Some("Ctrl+D"), || { /* ... */ })
        .separator()
        .checked("Solo", &mut self.solo)
        .disabled("Export (unavailable)")
        .show(ui);
});
```

---

## FloatingPanel

```rust
use egui_expressive::FloatingPanel;

FloatingPanel::new(ui.id().with("mixer"), "Mixer")
    .default_pos(Pos2::new(100.0, 100.0))
    .default_size(Vec2::new(400.0, 300.0))
    .resizable(true)
    .open(&mut self.mixer_open)
    .show(ctx, |ui| {
        // mixer content
    });
```

---

## DragReorder

Drag-to-reorder list. Items are reordered in-place when dropped.

```rust
use egui_expressive::DragReorder;

DragReorder::new(ui.id().with("tracks"), &mut self.tracks)
    .show(ui, |ui, item, _idx| {
        ui.label(&item.name);
    });
```

---

## VerticalDrag

Minimal vertical drag fader — a thin fill bar with a notch. Useful for compact channel strips or parameter rows.

```rust
use egui_expressive::VerticalDrag;

ui.add(
    VerticalDrag::new(&mut self.value, 0.0..=1.0)
        .size(Vec2::new(16.0, 80.0))
        .label("VOL"),
);
```

Hold Shift for fine control.

---

## CollapsePanel

Animated collapsible section with a rotating arrow indicator.

```rust
use egui_expressive::CollapsePanel;

CollapsePanel::new(ui.id().with("fx"), "FX Chain", &mut self.fx_open)
    .show(ui, |ui| {
        // content shown when expanded
        ui.label("Reverb");
        ui.label("Delay");
    });
```

The panel animates open/close with a smoothstep ease.

---

## ActiveStepBar

A row of thin rectangles that highlights the active step. Reusable for step sequencers, progress indicators, and paginators.

```rust
use egui_expressive::ActiveStepBar;

// 16-step bar, step 4 active
ui.add(
    ActiveStepBar::new(16, self.current_step)
        .height(4.0)
        .color(Color32::from_rgb(100, 180, 255))
        .inactive_color(Color32::from_gray(50))
        .gap(2.0),
);
```

---

## Badge

A rounded pill with centered text. Reusable for track numbers, notification counts, status labels, and version tags.

```rust
use egui_expressive::Badge;

// Track index badge
ui.add(Badge::new("1").color(Color32::from_rgb(80, 120, 200)));

// Status label
ui.add(Badge::new("LIVE").color(Color32::from_rgb(200, 60, 60)));

// Version tag
ui.add(Badge::new("v0.3").color(Color32::from_gray(60)).text_color(Color32::from_gray(200)));
```

---

## RotatedLabel

Renders text at an arbitrary angle. Handles hit-testing and sizing automatically.

```rust
use egui_expressive::RotatedLabel;

// 90° vertical label (bottom-to-top) — for axis labels, sidebar tabs
ui.add(RotatedLabel::vertical("CHANNEL 1").color(Color32::from_gray(180)));

// Custom angle
ui.add(RotatedLabel::new("DIAGONAL", 45.0).font_size(10.0));
```

---

## DragNumber

A draggable numeric display — like FL Studio's BPM counter. Shows a number inline; click-drag horizontally to change the value.

- **Drag left/right** — change value at `speed` units per pixel
- **Shift + drag** — fine control (0.1× speed)
- **Double-click** — type a value directly
- **Right-click** — reset to `default_value`

```rust
use egui_expressive::DragNumber;

// BPM control
ui.add(
    DragNumber::new(&mut self.bpm, 60.0..=300.0)
        .label("BPM")
        .default_value(120.0)
        .speed(1.0)
        .decimals(1),
);

// Pitch semitones with suffix
ui.add(
    DragNumber::new(&mut self.pitch, -24.0..=24.0)
        .label("PITCH")
        .default_value(0.0)
        .speed(0.5)
        .decimals(0)
        .suffix(" st"),
);

// Compact, no label
ui.add(DragNumber::new(&mut self.tempo, 20.0..=999.0).width(48.0));
```
