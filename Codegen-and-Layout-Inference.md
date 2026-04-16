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
