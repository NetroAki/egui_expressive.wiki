# Icons

The `icons` module provides Material Symbols icon rendering via font glyphs and a set of 60 pre-defined codepoints.

## Icon widget

```rust
use egui_expressive::{Icon, IconSize, icon_constants};

// Render a play icon
ui.add(
    Icon::new(icon_constants::PLAY)
        .icon_size(IconSize::Md)
        .color(Color32::WHITE),
);
```

## IconButton

```rust
use egui_expressive::{IconButton, icon_constants};

let response = ui.add(
    IconButton::new(icon_constants::SETTINGS)
        .size(32.0)
        .color(Color32::from_gray(180))
        .active(self.settings_open),
);
if response.clicked() {
    self.settings_open = !self.settings_open;
}
```

## Available icon constants

All constants are in `egui_expressive::icon_constants`:

| Constant | Symbol |
|----------|--------|
| `PLAY` | ▶ |
| `PAUSE` | ⏸ |
| `STOP` | ⏹ |
| `RECORD` | ⏺ |
| `MIC` | 🎤 |
| `VOLUME_UP` | 🔊 |
| `ARROW_BACK` | ← |
| `CLOSE` | ✕ |
| `MENU` | ☰ |
| `ADD` | + |
| `EDIT` | ✏ |
| `DELETE` | 🗑 |
| `SAVE` | 💾 |
| `SEARCH` | 🔍 |
| `CHECK` | ✓ |
| `SETTINGS` | ⚙ |
| `FOLDER` | 📁 |
| `FILE` | 📄 |
| `STAR` | ★ |
| `WARNING` | ⚠ |
| `ERROR` | ✕ |
| ... | 60 total |

## Loading the icon font

Icons require the Material Symbols font to be loaded at startup:

```rust
let mut fonts = egui::FontDefinitions::default();
fonts.font_data.insert(
    "material_symbols".to_owned(),
    egui::FontData::from_static(include_bytes!("../assets/MaterialSymbolsOutlined.ttf")),
);
fonts.families
    .entry(egui::FontFamily::Name("icons".into()))
    .or_default()
    .push("material_symbols".to_owned());
ctx.set_fonts(fonts);
```

Download Material Symbols from [fonts.google.com/icons](https://fonts.google.com/icons).
