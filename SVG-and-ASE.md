# SVG and ASE

The `svg` module provides SVG path parsing and Adobe Swatch Exchange (ASE) color palette import.

## SVG path parsing

Convert SVG `d` attribute strings to egui shapes.

```rust
use egui_expressive::{svg_path_to_shape, svg_path_to_points};

// Parse an SVG path to a filled shape
let shape = svg_path_to_shape(
    "M 10 10 L 100 10 L 100 100 Z",
    Color32::from_rgb(100, 150, 200),  // fill
    Stroke::new(1.0, Color32::WHITE),  // stroke
);
ui.painter().add(shape);

// Just get the points
let points = svg_path_to_points("M 0 0 C 50 0 50 100 100 100");
```

Supported commands: `M/m`, `L/l`, `H/h`, `V/v`, `C/c`, `Q/q`, `S/s`, `T/t`, `A/a`, `Z/z`.

## Parsing a full SVG file

```rust
use egui_expressive::svg_to_shapes;

let svg = std::fs::read_to_string("icon.svg").unwrap();
let shapes = svg_to_shapes(&svg);

for (shape, bounds) in shapes {
    ui.painter().add(shape);
}
```

## SVG color parsing

```rust
use egui_expressive::parse_svg_color;

let color = parse_svg_color("#ff6b35").unwrap();
let color = parse_svg_color("rgb(255, 107, 53)").unwrap();
let color = parse_svg_color("rgba(255, 107, 53, 0.8)").unwrap();
```

## Adobe Swatch Exchange (ASE)

Import color palettes from `.ase` files exported by Illustrator, Photoshop, or InDesign.

```rust
use egui_expressive::{parse_ase, ase_to_colors};

let bytes = std::fs::read("brand_colors.ase").unwrap();

// Named colors
let named = parse_ase(&bytes).unwrap();
for (name, color) in &named {
    println!("{}: {:?}", name, color);
}

// Just the colors
let colors = ase_to_colors(&bytes).unwrap();
```

Supports RGB, CMYK (converted to RGB), and Grayscale color models.
