# Getting Started

## Installation

Add to your `Cargo.toml`:

```toml
[dependencies]
egui_expressive = { git = "https://github.com/NetroAki/egui_expressive" }
egui = "0.31"

[dev-dependencies]
eframe = "0.31"
```

The `debug` feature is on by default — it enables `DebugOverlay` and `DevToolsPanel`. To disable in release:

```toml
egui_expressive = { git = "...", default-features = false }
```

---

## Your first widget

```rust
use egui_expressive::Knob;

struct MyApp {
    gain: f64,
}

impl eframe::App for MyApp {
    fn update(&mut self, ctx: &egui::Context, _frame: &mut eframe::Frame) {
        egui::CentralPanel::default().show(ctx, |ui| {
            ui.add(
                Knob::new(&mut self.gain, -60.0..=6.0)
                    .size(48.0)
                    .label("GAIN")
                    .default_value(0.0),
            );
        });
    }
}

fn main() {
    eframe::run_native(
        "My App",
        eframe::NativeOptions::default(),
        Box::new(|_cc| Ok(Box::new(MyApp { gain: 0.0 }))),
    ).unwrap();
}
```

---

## Project structure

The crate is split into focused modules. You can use them independently:

| Module | Import path | What it gives you |
|--------|-------------|-------------------|
| `draw` | `egui_expressive::draw` | Layered painting, shape builders |
| `style` | `egui_expressive::style` | Design tokens, visual states |
| `state` | `egui_expressive::state` | Persistent state, state machines |
| `interaction` | `egui_expressive::interaction` | Drag, pan/zoom |
| `animation` | `egui_expressive::animation` | Easing, tweens, springs |
| `surface` | `egui_expressive::surface` | Large canvas culling |
| `widgets` | `egui_expressive::widgets` | Ready-made controls |
| `layout` | `egui_expressive::layout` | Stack macros |
| `m3` | `egui_expressive::m3` | Material Design 3 |
| `blur` | `egui_expressive::blur` | Soft shadows |
| `figma` | `egui_expressive::figma` | Token exporter |
| `debug` | `egui_expressive::debug` | Debug overlays |
| `devtools` | `egui_expressive::devtools` | Live property editor |
| `tailwind` | `egui_expressive::tailwind` | Tw style builder |
| `swiftui` | `egui_expressive::swiftui` | SwiftUI-style helpers |

Most commonly used types are also re-exported at the crate root (`egui_expressive::Knob`, `egui_expressive::Tween`, etc.).

---

## Running the examples

```bash
git clone https://github.com/NetroAki/egui_expressive
cd egui_expressive

# DAW control strip (Knob + Fader + Meter + StepGrid)
cargo run --example daw_strip

# Step sequencer with BPM control
cargo run --example step_sequencer

# Large timeline canvas with viewport culling
cargo run --example timeline
```
