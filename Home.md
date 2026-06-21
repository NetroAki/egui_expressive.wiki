# egui_expressive

`egui_expressive` is an expressive design layer on top of [egui](https://github.com/emilk/egui) 0.34. It helps build polished immediate-mode interfaces with design tokens, drawing primitives, animation helpers, Material Design-inspired widgets, DAW/editor controls, SVG/design-tool utilities, and bounded platform smoke checks.

**Repository:** https://github.com/NetroAki/egui_expressive  
**Crate:** https://crates.io/crates/egui_expressive  
**License:** MIT

> `0.1.0` is a pre-1.0 release. Linux is the primary runtime-validated desktop path. Other platform and fidelity claims are documented as bounded evidence, not blanket production guarantees.

---

## What's in this wiki

| Page | What it covers |
|------|----------------|
| [[Getting Started]] | Installation, first widget, project setup |
| [[Platform Support]] | Linux, Web, Android, and planned platform support boundaries |
| [[Release Scope]] | What `0.1.0` does and does not claim |
| [[Drawing and Shapes]] | LayeredPainter, ShapeBuilder, shadows, gradients |
| [[Style and Theming]] | DesignTokens, VisualState, color palettes, text styles |
| [[State Management]] | StateSlot, StateMachine, InteractionState |
| [[Interaction]] | DragDelta, PanZoom, gesture helpers |
| [[Animation]] | Easing, Tween, Spring, Transition |
| [[Large Surfaces]] | LargeCanvas, ViewportCuller — 50k+ px canvases |
| [[Widgets]] | Knob, Fader, Meter, StepGrid, ChannelStrip, and more |
| [[Layout Macros]] | vstack!, hstack!, zstack!, Tw style builder |
| [[Material Design 3]] | Evidence-scoped M3-inspired component family |
| [[Figma Integration]] | Figma Tokens JSON → Rust code exporter |
| [[Debug and DevTools]] | DebugOverlay, runtime property editor |
| [[Blur Effects]] | Soft shadows, glow, image blur |
| [[SwiftUI Patterns]] | ViewModifier, GeometryProxy, Navigator, ScrollList |
| [[Cookbook]] | Common patterns: DAW strip, step sequencer, timeline |
| [[Theme and Elevation]] | SemanticColors, Theme, Elevation, Border |
| [[Typography System]] | TypeSpec, TypeScale, render_text, TypeLabel |
| [[Icons]] | Icon widget, IconButton, Material Symbols codepoints |
| [[SVG and ASE]] | SVG path parsing and ASE color palettes |
| [[Codegen and Layout Inference]] | Design-tool scaffold generation and bounded layout inference |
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

- **egui is the floor.** APIs compose with egui's renderer, layout model, and interaction system.
- **Zero cost when unused.** Optional GPU/editor paths stay opt-in.
- **Builders terminate into egui types.** Low-level escape hatches remain available.
- **State machines over boolean soup.** Rich controls model state explicitly.
- **Culling is first class.** Large canvases should remain responsive.
