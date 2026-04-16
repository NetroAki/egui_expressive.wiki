# Codegen and Layout Inference

The `codegen` module converts exported design data (SVG or JSON sidecar) into egui Rust scaffold code.

## Workflow

1. Export artboard from Illustrator using the `illustrator-plugin`
2. Get a JSON sidecar + initial Rust scaffold
3. Use `svg_to_rust_scaffold` for SVG-only workflows
4. Fill in interactivity on top of the scaffold

## svg_to_rust_scaffold

```rust
use egui_expressive::{svg_to_rust_scaffold, InferenceOptions, EmitMode};

let svg = std::fs::read_to_string("artboard.svg").unwrap();

let options = InferenceOptions {
    use_naming_hints: true,
    infer_gaps: true,
    emit_mode: EmitMode::Responsive,
    ..Default::default()
};

let rust_code = svg_to_rust_scaffold(&svg, "my_screen", options);
println!("{}", rust_code);
```

## EmitMode

Controls how the generated code positions elements:

| Mode | Description |
|------|-------------|
| `Absolute` | Absolute pixel coordinates (good for decorative shapes) |
| `Responsive` | Uses `flex_row!`/`flex_col!` macros (default, recommended) |
| `Hybrid` | Layout containers are responsive, decorative shapes are absolute |

## Naming conventions

Name your Illustrator layers to guide layout inference:

| Layer name | Inferred as |
|------------|-------------|
| `row-*` | Horizontal flex row |
| `col-*` | Vertical flex column |
| `panel-left` / `panel-right` | Side panel |
| `btn-*` | Button |
| `card-*` | Card container |
| `scroll-*` | Scroll area |
| `divider` | Horizontal rule |
| `spacer` | Flexible spacer |
| `badge-*` | Badge |
| `icon-*` | Icon |
| `gap-16` | Fixed 16px gap |

## Diffing sidecars

When the designer updates the `.ai` file, diff the new export against the old one:

```rust
use egui_expressive::{diff_sidecars, SidecarChange};

let old = std::fs::read_to_string("v1_sidecar.json").unwrap();
let new = std::fs::read_to_string("v2_sidecar.json").unwrap();

for change in diff_sidecars(&old, &new) {
    match change {
        SidecarChange::Added(el) => println!("+ {}", el.id),
        SidecarChange::Removed(id) => println!("- {}", id),
        SidecarChange::Moved { id, old_pos, new_pos } =>
            println!("~ {} moved {:?} → {:?}", id, old_pos, new_pos),
        SidecarChange::ColorChanged { id, old, new } =>
            println!("~ {} color changed", id),
        _ => {}
    }
}
```

## parse_json_sidecar

Parse a JSON sidecar directly:

```rust
use egui_expressive::parse_json_sidecar;

let json = std::fs::read_to_string("artboard_sidecar.json").unwrap();
let (info, elements) = parse_json_sidecar(&json).unwrap();

println!("Artboard: {} ({}×{})", info.name, info.width, info.height);
for el in &elements {
    println!("  {} at ({}, {})", el.id, el.x, el.y);
}
```

---

## Multi-file output

The plugin exports a complete Rust module structure. Use `generate_multi_file_output` to produce all files at once:

```rust
use egui_expressive::{
    generate_multi_file_output, ArtboardOutput, MultiFileOutput,
    infer_layout, parse_json_sidecar, InferenceOptions,
};

// Parse each artboard's sidecar
let (info, elements) = parse_json_sidecar(&json).unwrap();
let nodes = infer_layout(&elements, &InferenceOptions::default());

let artboards = vec![
    ArtboardOutput {
        name: info.name.clone(),
        nodes,
        bg_color: None,
        artboard_w: info.width,
        artboard_h: info.height,
        text_fields: vec!["email".into(), "password".into()],
        button_labels: vec!["Sign In".into(), "Forgot Password".into()],
    },
];

let output: MultiFileOutput = generate_multi_file_output(&artboards);

// Write files
std::fs::write("generated/mod.rs", &output.mod_rs).unwrap();
std::fs::write("generated/tokens.rs", &output.tokens_rs).unwrap();
std::fs::write("generated/state.rs", &output.state_rs).unwrap();
std::fs::write("generated/components.rs", &output.components_rs).unwrap();
for (filename, content) in &output.artboard_files {
    std::fs::write(format!("generated/{}", filename), content).unwrap();
}
```

### Generated file structure

```
generated/
├── mod.rs          ← pub mod tokens; pub mod state; pub mod login_screen; ...
├── tokens.rs       ← pub const SURFACE: Color32 = ...; pub const SPACING_MD: f32 = 16.0;
├── state.rs        ← pub struct LoginScreenState { pub email: String, ... }
│                      pub enum LoginScreenAction { SignIn, ForgotPassword }
├── components.rs   ← pub fn styled_button(ui: &mut Ui, label: &str) -> Response { ... }
├── login_screen.rs ← pub fn draw_login_screen(ui: &mut Ui, state: &mut LoginScreenState) { ... }
└── login_screen.json
```

### Standalone file generators

```rust
use egui_expressive::{
    generate_tokens_file, generate_state_file, generate_mod_file,
    generate_components_file, ArtboardState, ComponentDef,
};
use std::collections::HashMap;
use egui::Color32;

// tokens.rs
let mut colors = HashMap::new();
colors.insert("SURFACE".into(), Color32::from_rgb(28, 27, 31));
colors.insert("PRIMARY".into(), Color32::from_rgb(187, 177, 255));
let tokens = generate_tokens_file(&colors, &[8.0, 16.0, 24.0]);

// state.rs
let artboards = vec![ArtboardState {
    name: "LoginScreen".into(),
    text_fields: vec!["email".into(), "password".into()],
    button_labels: vec!["SignIn".into()],
}];
let state = generate_state_file(&artboards);

// mod.rs
let mod_file = generate_mod_file(&["login_screen", "dashboard"]);

// components.rs
let components = vec![ComponentDef {
    name: "primary_button".into(),
    fill: Color32::from_rgb(187, 177, 255),
    rounding: 20.0,
    text_size: 14.0,
    text_color: Color32::from_rgb(56, 30, 114),
}];
let comps = generate_components_file(&components);
```

---

## Illustrator plugin installation

### Windows
```
illustrator-plugin/install.bat
```
Double-click to auto-detect your Illustrator version and install.

### macOS
```bash
cd illustrator-plugin && chmod +x install.sh && ./install.sh
```

### Manual
Copy `manifest.json`, `plugin.js`, `index.html` to:
- **Windows**: `%APPDATA%\Adobe\UXP\PluginsStorage\ILST\28\develop\egui_expressive_export\`
- **macOS**: `~/Library/Application Support/Adobe/UXP/PluginsStorage/ILST/28/develop/egui_expressive_export\`

Replace `28` with your Illustrator version (28=2024, 27=2023, 26=2022).

### Third-party plugin effects

The plugin detects and annotates elements affected by third-party plugins:

| Effect type | Detection | Fallback |
|-------------|-----------|---------|
| Gradient mesh (`MeshItem`) | Detected | Approximate with `radial_gradient` |
| Envelope/3D (`PluginItem`) | Detected | Manual recreation required |
| Pattern fill | Name + matrix readable | Tile artwork not accessible |
| Art/pattern brush | Detected | Expand to get path data |
| Live effects (Phantasm, Astute) | Presence detected | Parameters not accessible |

Elements with opaque effects are flagged in the plugin UI and emit `// ⚠️` comments in generated code.
