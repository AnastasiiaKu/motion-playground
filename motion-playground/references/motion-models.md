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
8. Spinners and progress
9. Mapping values to code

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
| Stiffness | 100–1000 |
| Damping ratio | 0.3–1 (1 = no bounce) |
| Press squish | 0.85–1× |

Expose the **damping ratio**, not raw damping: it means the same at every stiffness, and it's what Android's `SpringForce` and most JS libraries take (raw damping = ratio × 2 × √stiffness for mass 1). Raw damping makes much of the slider do nothing at low stiffness.

Damped spring step (mass 1), `ms` since release:

```js
function step(ms, k, z) { if (ms <= 0) return 0; const w = Math.sqrt(k), t = ms / 1000;
  if (z >= 0.999) return 1 - Math.exp(-w * t) * (1 + w * t);           // critically damped
  const wd = w * Math.sqrt(1 - z * z);
  return 1 - Math.exp(-z * w * t) * (Math.cos(wd * t) + (z * w / wd) * Math.sin(wd * t)); }
// pop: rise to the peak, then settle on the spring
const s = u < P.rise ? 1 + (P.peak - 1) * (1 - (1 - u / P.rise) ** 3) : P.peak + (1 - P.peak) * step(u - P.rise, P.stiffness, P.ratio);
```

Settle time, for `length()`: the spring is within 0.5 % of rest after about `-ln(0.005) / (ratio × √stiffness)` seconds when ratio < 1. Work it out once per value change, not per frame:

```js
let st = { k: 0, z: 0, ms: 0 };
const settle = (k, z) => (st.k === k && st.z === z) ? st.ms : (st = { k, z, ms: 1000 * Math.log(200) / (Math.min(z, 1) * Math.sqrt(k)) }).ms;
```

Offer a **Curve / Spring** choice (`seg`) when either could ship, and grey out the other mode's settings with `needs`. A spring can't be a plain CSS transition: it needs CSS `linear()` easing sampled from `step`, the Web Animations API with the same samples, or a spring library. Say so when the values come back.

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
- **Show both sizes:** an enlarged view to judge detail, and actual size to judge feel (`ACTUAL_SIZE`). Tapping a preview replays the change; use `onTap()` if a tap should also flip the state. For a change with two directions (on and off), let one play show both, then pause.
- **Press feedback** (what happens while the finger is down) is often what makes a control feel tactile: squish, stretch toward the destination, a lift shadow. Keep the press time a fixed demo value unless the code has one.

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

## 8. Spinners and progress

Indeterminate spinners feel mechanical when a fixed arc turns at a constant speed. The usual cure is an arc that grows and shrinks while it turns: the front edge runs ahead, then the back edge catches up.

| Control | Range |
|---|---|
| Time per turn | 400–4000 ms |
| Speed within a turn | curve (linear for a steady base turn) |
| Shortest arc / longest arc | 5–180° / 5–330° |
| Grow and shrink time | 400–4000 ms |
| Grow and shrink curve | cubic-bezier (`0.4, 0, 0.2, 1` is a good start) |
| Stroke width | 2–8 px, at the real size |
| Ends | seg: flat / round |
| Track ring | toggle |

Grey out the grow-and-shrink controls while the shortest and longest arc are equal: `needs: P => P.longest !== P.shortest`. In the drawing, use `Math.min` and `Math.max` of the two, so dragging one past the other still works.

Draw it as an SVG circle with a stroke, so the arc can change length. Each grow-and-shrink cycle has two halves:

```js
const C = 2 * Math.PI * r;                                   // circumference
const mod = (a, n) => ((a % n) + n) % n;                     // stays positive for negative t
const lo = Math.min(P.shortest, P.longest), hi = Math.max(P.shortest, P.longest), span = hi - lo;
const base = 360 * bez(P.spinEase)(mod(t, P.turn) / P.turn); // steady rotation, degrees
const k = Math.floor(t / P.cycle), u = mod(t, P.cycle) / P.cycle, e = bez(P.arcEase);
const grow = u < 0.5, p = e(grow ? u * 2 : u * 2 - 1);
const len = grow ? lo + span * p : hi - span * p;            // arc length, degrees
const lead = k * span + (grow ? 0 : span * p);               // back edge moves on as the front waits
// stroke-dasharray: arc length, rest of the ring; rotate to put the back edge where it belongs
arc.setAttribute("stroke-dasharray", `${(len / 360 * C).toFixed(2)} ${C}`);
// -90 starts the back edge at 12 o'clock; - lo / 2 centres the shortest arc on the top, like border-top
arc.setAttribute("transform", `rotate(${(base + lead - 90 - lo / 2).toFixed(2)})`);
```

Each cycle moves the back edge on by `span`, which keeps the motion continuous from one cycle to the next. Original for a plain CSS spinner is usually `shortest = longest = its arc` with a linear turn. Reproduce the CSS exactly, flat ends included: a `border-top` arc on a round box ends in straight cuts. Check `box-sizing` too: without a border-box rule, a 40 px spinner with a 4 px border is really 48 px across. If the CSS alone doesn't settle it, pick one and ask the person.

**Determinate progress** (a bar or ring that fills to a value) is a state change instead (section 6). Its controls are the time to reach a new value, the curve, and whether the bar overshoots or a pulse plays at 100 %.

In code, spinners map to `stroke-dasharray` and `stroke-dashoffset` keyframes in CSS, `@keyframes` for the base rotation, `CircularProgressIndicator`-style custom drawing on Android, and a `CAShapeLayer` `strokeStart`/`strokeEnd` animation on iOS. A bordered `div` can't grow its arc, so say when the spinner has to become an SVG.

## 9. Mapping values to code

Keep the target's motion values in one place, with names that match the playground's labels.

- **CSS:** `transition: transform 320ms cubic-bezier(.34,1.56,.64,1) 40ms;` or `@keyframes` with `animation-timing-function` per keyframe (the curve between two keyframes). Use percentages of the total for holds.
  - **Press and release:** a transition uses the timing on the rule for the state being *entered*. So the press timing goes on `:active` (`.btn:active { transform: scale(.94); transition: transform 70ms cubic-bezier(.2,0,0,1); }`) and the release timing on the base rule (`.btn { transition: transform 300ms ease-out; }`). A spring release needs `linear()` sampled from the spring, or JS that runs on `pointerup`.
- **Web Animations API:** `el.animate(keyframes, { duration, delay, easing: 'cubic-bezier(...)' })`.
- **Animation libraries:** most React and JS libraries take `ease: [x1, y1, x2, y2]` for curves and `{ type: 'spring', stiffness, damping, mass }` for springs, where `damping = ratio × 2 × √stiffness` at mass 1. Check which units the library uses before copying numbers across.
- **Android:** `PathInterpolator(x1, y1, x2, y2)` for curves, `SpringAnimation` with `SpringForce` stiffness and damping ratio (use the playground's ratio as is), and `AnimatorSet` with start delays for lag and stagger. `AnimatedVectorDrawable` for widgets and icons.
- **iOS:** `CAMediaTimingFunction(controlPoints:)`, `UIView.animate(withDuration:delay:usingSpringWithDamping:...)` or `CASpringAnimation` (stiffness, damping).
- **Lottie / After Effects:** curves become keyframe influence and speed. Say so when values can't match exactly.

When the target can't express something (no custom curves, no per-layer delay), pick the closest equivalent, and tell the person what differs and by how much.
