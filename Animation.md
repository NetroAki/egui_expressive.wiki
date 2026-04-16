# Animation

All animation state is stored in egui's memory, keyed by `Id`. No retained objects — just call the same function every frame and it handles the rest.

---

## Easing curves

```rust
use egui_expressive::animation::Easing;

let eased = Easing::EaseOut.apply(t); // t in 0.0..=1.0
```

Available variants:

| Variant | Description |
|---------|-------------|
| `Linear` | No easing |
| `EaseIn` | Cubic, slow start |
| `EaseOut` | Cubic, slow end |
| `EaseInOut` | Cubic, slow start and end |
| `EaseInBack` | Overshoot on entry |
| `EaseOutBack` | Overshoot on exit |
| `EaseInOutBack` | Overshoot both ends |
| `EaseOutBounce` | Bounce on exit |
| `EaseInBounce` | Bounce on entry |
| `CubicBezier(p1x, p1y, p2x, p2y)` | Custom CSS-style cubic bezier |

---

## Tween

Animate a `f32` or `Color32` from its current value to a target over a fixed duration.

```rust
use egui_expressive::{Tween, animation::Easing};

let tween = Tween::new(ui.id().with("opacity"), 0.2, Easing::EaseOut);

// Call every frame — returns the current animated value
let opacity = tween.animate_f32(ctx, target_opacity, 1.0 /* default */);
let color   = tween.animate_color(ctx, target_color, Color32::WHITE);
```

The tween detects when `target` changes and restarts from the current value. It requests a repaint automatically while animating.

---

## Spring

Physics-based spring animation. Good for snappy, natural-feeling motion.

```rust
use egui_expressive::animation::Spring;

// stiffness=200, damping=20 — snappy with slight overshoot
let spring = Spring::new(ui.id().with("pos_x"), 200.0, 20.0);
let x = spring.animate(ctx, target_x, 0.0 /* default */);
```

The spring uses semi-implicit Euler integration and settles automatically (stops requesting repaints when velocity < 0.01 and displacement < 0.001).

---

## Transition shorthand

For the common case of "animate this value when it changes":

```rust
use egui_expressive::{Transition, transition_f32, transition_color};

// Preset transitions
let t = Transition::hover();  // 120ms EaseInOut
let t = Transition::panel();  // 200ms EaseOut
let t = Transition::press();  // 80ms EaseIn

// One-liner animated value
let bg_alpha = transition_f32(ctx, id.with("bg"), target_alpha, &Transition::hover(), 0.0);
let color    = transition_color(ctx, id.with("col"), target_color, &Transition::hover(), Color32::TRANSPARENT);
```

---

## AnimSequence

Chain multiple animation steps in order:

```rust
use egui_expressive::animation::{AnimSequence, AnimStep, Easing};

let seq = AnimSequence::new(
    ui.id().with("intro"),
    vec![
        AnimStep { target: 0.0, duration: 0.0, easing: Easing::Linear },  // start at 0
        AnimStep { target: 1.0, duration: 0.3, easing: Easing::EaseOut }, // fade in
        AnimStep { target: 0.8, duration: 0.1, easing: Easing::EaseIn },  // settle
    ],
);

seq.play(ctx);
let value = seq.animate(ctx); // 0.0..=1.0
```

---

## Practical example: animated hover highlight

```rust
let response = ui.allocate_rect(rect, Sense::hover());

let highlight = transition_f32(
    ctx,
    response.id.with("highlight"),
    if response.hovered() { 1.0 } else { 0.0 },
    &Transition::hover(),
    0.0,
);

let bg = with_alpha(Color32::WHITE, highlight * 0.08);
ui.painter().rect_filled(rect, 4.0, bg);
```
