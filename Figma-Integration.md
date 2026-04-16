# Figma Integration

## Figma Tokens exporter

The `figma-export` binary converts a Figma Tokens plugin JSON export into Rust source code that constructs a `DesignTokens` value.

### Export from Figma

1. Install the [Figma Tokens](https://www.figma.com/community/plugin/843461159747178978) plugin in Figma.
2. In the plugin, go to **Export** and save as JSON.

### Run the exporter

```bash
cargo run --bin figma-export -- tokens.json
```

This prints Rust code to stdout. Redirect it to a file:

```bash
cargo run --bin figma-export -- tokens.json > src/design_tokens.rs
```

### What it generates

The output is a function like:

```rust
pub fn design_tokens() -> egui_expressive::DesignTokens {
    egui_expressive::DesignTokens {
        surface: egui_expressive::SurfacePalette {
            s50:  egui::Color32::from_rgba_unmultiplied(250, 250, 250, 255),
            s100: egui::Color32::from_rgba_unmultiplied(240, 240, 245, 255),
            // ...
        },
        accent: egui_expressive::AccentColors {
            active: egui::Color32::from_rgba_unmultiplied(100, 180, 255, 255),
            // ...
        },
        // ...
    }
}
```

### Use it at startup

```rust
mod design_tokens;

// In your app setup:
design_tokens::design_tokens().store(ctx);
```

### Supported token types

The exporter handles:
- Color tokens (`#rrggbb`, `#rrggbbaa`, `rgb()`, `rgba()`)
- Spacing tokens (mapped to `SpacingScale`)
- Border radius tokens (mapped to rounding values)

Tokens not recognized by the exporter are silently skipped with sensible defaults.

---

## Using DesignTokens in code

```rust
use egui_expressive::DesignTokens;

// Load anywhere
let tokens = DesignTokens::load(ctx);

// Colors
let bg = tokens.surface.s900;
let card_bg = tokens.surface.s800;
let border = tokens.surface.s600;
let text = tokens.surface.s100;
let accent = tokens.accent.active;
let danger = tokens.accent.danger;

// Spacing
let gap = tokens.spacing.md;    // 8.0
let pad = tokens.spacing.lg;    // 12.0

// Shade lookup (Tailwind-style)
let mid = tokens.surface.shade(500);
```
