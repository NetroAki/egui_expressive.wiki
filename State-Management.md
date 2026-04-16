# State Management

egui is immediate mode — there's no retained widget tree. State lives in `egui::Memory`, keyed by `Id`. These helpers make that ergonomic.

---

## StateSlot\<T\>

A typed persistent memory slot. Reads and writes a single value in egui's memory.

```rust
use egui_expressive::StateSlot;

let slot: StateSlot<f32> = StateSlot::new(ui.id().with("my_value"));

// Read
let value = slot.get(ctx);                          // Option<f32>
let value = slot.get_or_insert(ctx, || 0.0);        // f32

// Write
slot.set(ctx, 1.0);

// Update in place
slot.update(ctx, 0.0, |v| *v += 0.1);

// Clear
slot.clear(ctx);
```

---

## StateMachine\<S\>

A state machine that tracks current and previous state, enabling change detection and guarded transitions.

```rust
use egui_expressive::StateMachine;

#[derive(Clone, PartialEq)]
enum PlayState { Stopped, Playing, Recording }

let sm: StateMachine<PlayState> = StateMachine::new(ui.id().with("transport"));

// Read current state
let state = sm.state(ctx, PlayState::Stopped);

// Set unconditionally
sm.set(ctx, PlayState::Playing);

// Guarded transition — only transitions if currently in one of the `from` states
let did_transition = sm.transition(ctx, &[PlayState::Stopped], PlayState::Playing);

// Detect changes this frame
if sm.changed(ctx, &PlayState::Stopped) {
    println!("State changed!");
}
```

---

## InteractionState

A snapshot of pointer and focus state for a widget response.

```rust
use egui_expressive::InteractionState;

let response = ui.allocate_rect(rect, Sense::click_and_drag());
let interaction = InteractionState::from_response(&response);

if interaction.clicked { /* ... */ }
if interaction.hovered { /* ... */ }
if interaction.dragging { /* ... */ }
if interaction.is_active() { /* hovered or pressed or dragging */ }

// Get the VisualVariant for styling
let variant = interaction.variant(is_selected, is_disabled);
```

---

## Practical patterns

### Expand/collapse toggle

```rust
let slot: StateSlot<bool> = StateSlot::new(id.with("expanded"));
let expanded = slot.get_or_insert(ctx, || false);

if ui.button(if expanded { "▼" } else { "▶" }).clicked() {
    slot.set(ctx, !expanded);
}

if expanded {
    ui.label("Expanded content");
}
```

### Drag value with memory

```rust
let slot: StateSlot<f64> = StateSlot::new(id.with("value"));
let mut value = slot.get_or_insert(ctx, || 0.5);

let response = ui.allocate_rect(rect, Sense::drag());
if response.dragged() {
    value = (value + response.drag_delta().y as f64 * -0.01).clamp(0.0, 1.0);
    slot.set(ctx, value);
}
```
