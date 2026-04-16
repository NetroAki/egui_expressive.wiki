# egui_expressive

An authoring-layer helper library on top of [egui](https://github.com/emilk/egui) 0.34. It reduces the boilerplate of building polished custom widgets — every shape, interaction, and pixel still goes through egui's own `Painter`, `Shape`, `Ui`, and `Response` systems.

**Repository:** https://github.com/NetroAki/egui_expressive  
**License:** MIT

---

## What's in this wiki

| Page | What it covers |
|------|----------------|
| [[Getting Started]] | Installation, first widget, project setup |
| [[Drawing and Shapes]] | LayeredPainter, ShapeBuilder, shadows, gradients |
| [[Style and Theming]] | DesignTokens, VisualState, color palettes, text styles |
| [[State Management]] | StateSlot, StateMachine, InteractionState |
| [[Interaction]] | DragDelta, PanZoom, gesture helpers |
| [[Animation]] | Easing, Tween, Spring, Transition |
| [[Large Surfaces]] | LargeCanvas, ViewportCuller — 50k+ px canvases |
| [[Widgets]] | Knob, Fader, Meter, StepGrid, ChannelStrip, and more |
| [[Layout Macros]] | vstack!, hstack!, zstack!, Tw style builder |
| [[Material Design 3]] | Full M3 component library (21 components) |
| [[Figma Integration]] | Figma Tokens JSON → Rust code exporter |
| [[Debug and DevTools]] | DebugOverlay, runtime property editor |
| [[Blur Effects]] | Soft shadows, glow, image blur |
| [[SwiftUI Patterns]] | ViewModifier, GeometryProxy, Navigator, ScrollList |
| [[Cookbook]] | Common patterns: DAW strip, step sequencer, timeline |
| [[Theme and Elevation]] | SemanticColors, Theme, Elevation, Border |
| [[Typography System]] | TypeSpec, TypeScale, render_text, TypeLabel |
| [[Icons]] | Icon widget, IconButton, 60 Material Symbols codepoints |
| [[SVG and ASE]] | SVG path parsing, full SVG import, ASE color palettes |
| [[Codegen and Layout Inference]] | Illustrator→Rust scaffold, diff_sidecars, naming conventions |
| [[Flex Layout]] | FlexContainer, FlexSize, flex_row!/flex_col!, aspect_ratio_fit |
| [[Transforms and Clipping]] | Transform2D, dashed strokes, clipped_rounded_rect |

---

## Quick example

```rust
use egui_expressive::{Knob, KnobStyle, vstack};

// In your egui update function:
vstack!(ui, gap: 8.0, {
    ui.add(
        Knob::new(&mut self.gain, -60.0..=6.0)
            .size(48.0)
            .label("GAIN")
            .style(KnobStyle::Default)
            .default_value(0.0),
    );
});
```

---

## Design philosophy

- **egui is the floor.** Nothing in this crate bypasses egui's renderer or layout engine.
- **Zero cost when unused.** Import only the modules you need.
- **Builders terminate into egui types.** `ShapeBuilder::rect(...).build()` returns `egui::Shape`.
- **State machines over boolean soup.** `StateMachine<S>` instead of five `bool` fields.
- **Culling is first class.** `ViewportCuller` is a core primitive, not an afterthought.
