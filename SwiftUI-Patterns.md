# SwiftUI Patterns

The `swiftui` module brings SwiftUI-inspired abstractions to egui: geometry readers, navigation stacks, virtualized scroll lists, and composable view modifiers.

---

## ViewModifier

A trait for reusable UI modifications — the egui equivalent of SwiftUI's `ViewModifier` protocol.

```rust
use egui_expressive::ViewModifier;

struct CardStyle {
    rounding: f32,
    bg: egui::Color32,
}

impl ViewModifier for CardStyle {
    fn modify(&self, ui: &mut egui::Ui, content: impl FnOnce(&mut egui::Ui)) {
        egui::Frame::none()
            .rounding(self.rounding)
            .fill(self.bg)
            .inner_margin(egui::Margin::same(12))
            .show(ui, |ui| content(ui));
    }
}

// Usage:
fn my_ui(ui: &mut egui::Ui) {
    CardStyle { rounding: 8.0, bg: egui::Color32::from_gray(40) }
        .modify(ui, |ui| {
            ui.label("Inside a card");
        });
}
```

---

## GeometryProxy

Provides the available size of a UI region to its children — like SwiftUI's `GeometryReader`.

```rust
use egui_expressive::GeometryProxy;

fn responsive_layout(ui: &mut egui::Ui) {
    GeometryProxy::read(ui, |ui, size| {
        if size.x > 600.0 {
            ui.horizontal(|ui| {
                ui.label("Sidebar");
                ui.separator();
                ui.label("Content");
            });
        } else {
            ui.vertical(|ui| {
                ui.label("Stacked layout");
            });
        }
    });
}
```

---

## Navigator

A push/pop navigation stack for multi-screen apps.

```rust
use egui_expressive::Navigator;

fn app_ui(ui: &mut egui::Ui) {
    let mut nav = Navigator::new(ui.id().with("nav"));

    if nav.depth(ui.ctx()) == 0 {
        ui.heading("Home");
        if ui.button("Go to Settings").clicked() {
            nav.push(ui.ctx());
        }
    } else {
        ui.heading("Settings");
        if ui.button("← Back").clicked() {
            nav.pop(ui.ctx());
        }
    }
}
```

---

## ScrollList

A virtualized scroll list that only renders visible rows — essential for large data sets (thousands of items).

```rust
use egui_expressive::ScrollList;

fn log_viewer(ui: &mut egui::Ui, logs: &[String]) {
    ScrollList::new(ui.id().with("logs"))
        .row_height(20.0)
        .show(ui, logs.len(), |ui, idx| {
            ui.label(&logs[idx]);
        });
}
```

Unlike `egui::ScrollArea`, `ScrollList` only calls your closure for rows that are actually visible, making it O(visible rows) regardless of total count.