# Motion models: which controls to offer, and how they map to code

Pick the models that fit the subject and combine them. Each section lists the controls worth exposing, good default ranges, and how to compute them in `draw()`.

## Contents
1. Timing and curves
2. Loops with phases (breathing, idle, loaders)
3. Layers and lag (follow-through)
4. Springs and pops
5. Stagger
6. State changes (select, toggle, appear and disappear)
7. Gestures on parts (tilt, blink, hop, turn)
8. Mapping values to code

---

## 1. Timing and curves

Almost every playground starts here.

| Control | Type | Range | Notes |
|---|---|---|---|
| Duration | range | 0–1000 ms (micro), 0.5–10 s (loops) | One per phase if phases differ |
| Delay | range | 0–300 ms | |
| Curve | curve | cubic-bezier | Use the curve editor; one per phase |

In `draw`: `const p = bez(P.curve)(clamp((t - P.delay) / P.dur))`.

Curves the person may like to start from: ease-in-out `0.37, 0, 0.63, 1`; gentle release `0.3, 0.1, 0.3, 1`; M3 emphasised decelerate `0.05, 0.7, 0.1, 1`; M3 standard `0.2, 0, 0, 1`; overshoot `0.34, 1.56, 0.64, 1`. A y-value outside 0–1 overshoots, which is fine for size but not for opacity: clamp opacity.

## 2. Loops with phases

Breathing, pulsing, idle bobbing and loaders loop through phases: in, hold, out, hold.

| Control | Range |
|---|---|
| In / out duration | 0.5–10 s |
| Hold full / hold empty | 0–3 s |
| In curve / out curve | cubic-bezier each |
| Amplitude | 0.5–1.5× of the drawn movement |

Compute a level 0..1 from the time in the cycle:

```js
const T = P.inh + P.hf + P.ex + P.he, u = ((t % T) + T) % T;
const level = u < P.inh ? bez(P.cin)(u / P.inh)
  : u < P.inh + P.hf ? 1
  : u < P.inh + P.hf + P.ex ? 1 - bez(P.cout)((u - P.inh - P.hf) / P.ex)
  : 0;
```

Then interpolate every moving part between its rest pose and its full pose: `x = rest + (full - rest) * level`. If the artwork has a drawn "full" pose (two SVG states with the same path structure), interpolate path coordinates directly. A phase caption ("Breathe in · 3") under each pane helps people judge timing.

## 3. Layers and lag

Parts that start a little after the part that drives them make the motion feel organic: body, then face, then ears, then whiskers or a scarf tail.

| Control | Range |
|---|---|
| Lag per layer | 0–300 ms |
| Follow (how far a part travels with its parent) | 0–150 % |

In `draw`, evaluate the level at `t - lag * layerIndex` for each layer, and scale its movement by its follow amount. Keep the order fixed and say it in the control's label ("Lag per layer (body, face, ears)").

## 4. Springs and pops

For a press, a selection pop or a bouncy arrival.

| Control | Range |
|---|---|
| Peak size | 1–1.4× |
| Time to peak | 40–250 ms |
| Stiffness | 100–900 |
| Damping | 5–50 |
| Press squish | 0.85–1× |

Damped spring step (mass 1), `ms` since release:

```js
function step(ms, k, c) { if (ms <= 0) return 0; const w = Math.sqrt(k), z = Math.min(0.995, c / (2 * w)), wd = w * Math.sqrt(1 - z * z), t = ms / 1000;
  return 1 - Math.exp(-z * w * t) * (Math.cos(wd * t) + (z * w / wd) * Math.sin(wd * t)); }
// pop: rise to the peak, then settle on the spring
const s = u < P.rise ? 1 + (P.peak - 1) * (1 - (1 - u / P.rise) ** 3) : P.peak + (1 - P.peak) * step(u - P.rise, P.stiffness, P.damping);
```

## 5. Stagger

For lists, icon sets, particles and multi-part icons.

| Control | Range |
|---|---|
| Stagger | 0–150 ms per item |
| Order | seg: in order / reverse / from centre / random (seeded) |

Evaluate each item at `t - i * stagger`.

## 6. State changes

For tabs, toggles, likes, checkboxes and anything that has an off state and an on state.

- **Entering:** background (pill, chip) grows from width × to 1, the fill appears (fade, cross-fade, rise as a clip, or instant), the icon pops.
- **Leaving:** the previous item fades out faster than the new one comes in. Expose "Fade-out time".
- **Original** for state changes is often "instant swap". Model that faithfully, with no transition at all, because that's the contrast the person wants to see.
- **Show both sizes:** an enlarged view to judge detail, and actual size to judge feel. Let people tap items in the preview to trigger the change, and offer Auto-play that steps through items.

## 7. Gestures on parts

These give an icon its character: a cat tilts its head and blinks, a gear turns, a calendar's rings hop, a heart beats twice.

| Gesture | Controls |
|---|---|
| Tilt | angle 0–15°, time |
| Blink | on/off, at (ms), duration |
| Turn | degrees per trigger |
| Hop | px, stagger |
| Beat | first and second size, gap |
| Float-away particle | on/off, height |

Keep each gesture in its own group named after the item ("Love: heart"). Use `needs` so a gesture's settings grey out while it's off.

## 8. Mapping values to code

Keep the target's motion values in one place, with names that match the playground's labels.

- **CSS:** `transition: transform 320ms cubic-bezier(.34,1.56,.64,1) 40ms;` or `@keyframes` with `animation-timing-function` per keyframe (the curve between two keyframes). Use percentages of the total for holds.
- **Web Animations API:** `el.animate(keyframes, { duration, delay, easing: 'cubic-bezier(...)' })`.
- **Animation libraries:** most React and JS libraries take `ease: [x1, y1, x2, y2]` for curves and `{ type: 'spring', stiffness, damping, mass }` for springs. Check which units the library uses before copying numbers across.
- **Android:** `PathInterpolator(x1, y1, x2, y2)` for curves, `SpringAnimation` with `SpringForce` stiffness and damping ratio (`ratio = damping / (2 * sqrt(stiffness))`), and `AnimatorSet` with start delays for lag and stagger. `AnimatedVectorDrawable` for widgets and icons.
- **iOS:** `CAMediaTimingFunction(controlPoints:)`, `UIView.animate(withDuration:delay:usingSpringWithDamping:...)` or `CASpringAnimation` (stiffness, damping).
- **Lottie / After Effects:** curves become keyframe influence and speed. Say so when values can't match exactly.

When the target can't express something (no custom curves, no per-layer delay), pick the closest equivalent, and tell the person what differs and by how much.
