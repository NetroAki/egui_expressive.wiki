# Material Design 3

The `m3` module provides a complete Material Design 3 component library. Components don't require you to adopt the full M3 system — use one widget, use all of them, or mix with your own.

---

## Setup

Apply the M3 theme once at startup. All components read it from egui's context.

```rust
use egui_expressive::M3Theme;

// In your app's new() or setup:
M3Theme::dark().store(ctx);

// Or light theme:
M3Theme::light().store(ctx);
```

---

## Color scheme

```rust
use egui_expressive::{M3ColorScheme, M3Theme};

// Load the current scheme
let scheme = M3Theme::load(ctx).colors;

// Use semantic color roles
painter.rect_filled(rect, 4.0, scheme.primary_container);
painter.text(pos, Align2::LEFT_TOP, "Hello", font_id, scheme.on_primary_container);
```

Key color roles: `primary`, `on_primary`, `primary_container`, `on_primary_container`, `secondary`, `tertiary`, `surface`, `on_surface`, `surface_container`, `outline`, `error`.

### Generate from a seed color

```rust
let scheme = M3ColorScheme::from_seed(Color32::from_rgb(103, 80, 164), true /* dark */);
M3Theme { colors: scheme, ..M3Theme::dark() }.store(ctx);
```

---

## Elevation

M3 elevation is tonal (color overlay), not shadow-based.

```rust
use egui_expressive::{M3Elevation, M3Theme};

let scheme = M3Theme::load(ctx).colors;
let surface = M3Elevation::Level2.surface_tint(scheme.surface, scheme.primary);
painter.rect_filled(rect, 4.0, surface);
```

Levels: `Level0` (0%), `Level1` (5%), `Level2` (8%), `Level3` (11%), `Level4` (12%), `Level5` (14%).

---

## Tier 1 components

### Button

```rust
use egui_expressive::{M3Button, M3ButtonVariant};

ui.add(M3Button::new("Save"));                          // Filled (default)
ui.add(M3Button::new("Cancel").tonal());                // Tonal
ui.add(M3Button::new("Learn more").outlined());         // Outlined
ui.add(M3Button::new("Skip").text_only());              // Text
ui.add(M3Button::new("Add").icon("add").enabled(true)); // With icon
```

### Card

```rust
use egui_expressive::{M3Card, M3CardVariant};

M3Card::new(M3CardVariant::Elevated).show(ui, |ui| {
    ui.label("Card content");
});
M3Card::new(M3CardVariant::Filled).show(ui, |ui| { /* ... */ });
M3Card::new(M3CardVariant::Outlined).show(ui, |ui| { /* ... */ });
```

### Switch, Checkbox, RadioButton

```rust
use egui_expressive::{M3Switch, M3Checkbox, M3RadioButton};

ui.add(M3Switch::new(&mut self.enabled));
ui.add(M3Checkbox::new(&mut self.checked, "Enable feature"));
ui.add(M3RadioButton::new(self.selected == 0, || self.selected = 0));
```

### Chip

```rust
use egui_expressive::{M3Chip, M3ChipVariant};

ui.add(M3Chip::new("Filter", M3ChipVariant::Filter, &mut self.active));
ui.add(M3Chip::new("Assist", M3ChipVariant::Assist, &mut self.active));
ui.add(M3Chip::new("Input", M3ChipVariant::Input, &mut self.active));
ui.add(M3Chip::new("Suggestion", M3ChipVariant::Suggestion, &mut self.active));
```

### Progress indicators

```rust
use egui_expressive::{M3LinearProgress, M3CircularProgress};

// Determinate
ui.add(M3LinearProgress::new(0.65));
ui.add(M3CircularProgress::new(0.65));

// Indeterminate
ui.add(M3LinearProgress::indeterminate());
ui.add(M3CircularProgress::indeterminate());
```

### Slider

```rust
use egui_expressive::M3Slider;

ui.add(M3Slider::new(&mut self.value, 0.0..=100.0).label("Volume"));
```

### Badge

```rust
use egui_expressive::M3Badge;

// Dot badge (no count)
ui.add(M3Badge::dot());

// Count badge
ui.add(M3Badge::count(12));
```

### Divider and Tooltip

```rust
use egui_expressive::{M3Divider, M3Tooltip};

ui.add(M3Divider::horizontal());
ui.add(M3Divider::vertical());
ui.add(M3Divider::horizontal().inset(16.0));

// Tooltip wraps any widget
ui.add(M3Tooltip::new(M3Button::new("Save"), "Ctrl+S"));
```

---

## Tier 2 components

### TextField

```rust
use egui_expressive::{M3TextField, M3TextFieldVariant};

ui.add(
    M3TextField::new(&mut self.text, "Search")
        .variant(M3TextFieldVariant::Filled)
        .leading_icon("search")
        .helper_text("Type to search"),
);

ui.add(
    M3TextField::new(&mut self.password, "Password")
        .variant(M3TextFieldVariant::Outlined)
        .password(true)
        .error(if self.password.len() < 8 { Some("Too short") } else { None }),
);
```

### Navigation

```rust
use egui_expressive::{M3NavigationBar, M3NavigationRail, M3NavItem};

// Bottom navigation bar
M3NavigationBar::new(&mut self.active_tab)
    .item(M3NavItem::new("home", "Home"))
    .item(M3NavItem::new("library_music", "Library"))
    .item(M3NavItem::new("settings", "Settings"))
    .show(ui);

// Side navigation rail
M3NavigationRail::new(&mut self.active_tab)
    .item(M3NavItem::new("home", "Home"))
    .item(M3NavItem::new("library_music", "Library"))
    .show(ui);
```

### Top app bar

```rust
use egui_expressive::{M3TopAppBar, M3TopAppBarVariant};

M3TopAppBar::new("My App", M3TopAppBarVariant::Small)
    .navigation_icon("menu")
    .action_icon("search")
    .action_icon("more_vert")
    .show(ui);
```

### List item

```rust
use egui_expressive::M3ListItem;

ui.add(M3ListItem::new("Track name").supporting_text("4:32").leading_icon("audio_file"));
ui.add(M3ListItem::two_line("Title", "Subtitle").trailing_icon("chevron_right"));
```

---

## Tier 3 components

### Dialog

```rust
use egui_expressive::M3Dialog;

M3Dialog::new("Delete track?")
    .body("This cannot be undone.")
    .confirm("Delete", || { self.delete_track(); })
    .cancel("Cancel", || {})
    .show(ctx, &mut self.dialog_open);
```

### Snackbar

```rust
use egui_expressive::{M3Snackbar, M3SnackbarState};

// In your app state:
snackbar: M3SnackbarState::default()

// Show a message:
self.snackbar.show("Track saved", 3.0 /* seconds */);

// In update():
M3Snackbar::new(&mut self.snackbar)
    .action("Undo", || { self.undo(); })
    .show(ctx);
```

### FAB

```rust
use egui_expressive::{M3Fab, M3FabSize, M3FabColor};

if ui.add(M3Fab::new("add", M3FabSize::Regular, M3FabColor::Primary)).clicked() {
    self.add_track();
}

// Extended FAB with label
if ui.add(M3Fab::extended("add", "New Track", M3FabColor::Primary)).clicked() {
    self.add_track();
}
```

### Dropdown menu

```rust
use egui_expressive::M3DropdownMenu;

M3DropdownMenu::new(&mut self.selected, &["Option A", "Option B", "Option C"])
    .show(ui);
```
