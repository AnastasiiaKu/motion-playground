---
name: motion-playground
description: "Builds an interactive motion-tuning playground, a single HTML page where the current animation (\"Original\") plays beside a new one (\"New\") driven by live sliders, switches and draggable easing curves, with Undo, Reset and a \"Copy values\" button whose text is then applied back to the real code. Use it whenever someone wants to design, tune, compare, prototype or \"feel out\" an animation or transition: a breathing or idle loop, a button or icon micro-interaction, a tab or navigation selection, a loader, a mascot or illustration that moves, enter and exit transitions, springs, easing curves, stagger or follow-through, even if they don't say \"playground\". Also use it when they paste values copied from such a playground and want them applied to their app."
license: CC BY 4.0 (see LICENSE.txt)
metadata:
  author: "Anastasiia Kucherenko"
  version: "0.4"
---

# Motion playground

Animation is hard to get right in words. People recognise good motion when they see it, but "a bit softer" or "less bouncy" is hard to turn into numbers. This skill closes that gap: it builds a page where the person tunes the motion by eye, Original beside New, and then hands back exact values that can be applied to the real code without guesswork.

The loop is always the same:

1. **Understand** what moves, what it looks like today, and where the code lives.
2. **Model** the motion as a few parameters with sensible ranges.
3. **Build** the playground from `assets/template.html`.
4. **Check** it in a browser, then share it.
5. **Apply** the values the person copies back, to the real code.
6. Repeat 4 and 5 as often as they like.

## 1. Understand the subject

Before drawing anything, find out:

- **What moves.** An icon, a character, a UI element, a whole screen. Get the real artwork: SVG files, the component's source, or exported paths. Real artwork matters because motion that looks right on a placeholder circle often looks wrong on the actual shape.
- **What "Original" is.** The behaviour that ships today, even if that's "no animation, it just switches". Original is the reference the person judges against, so it must be faithful. Read the current code to recover it (durations, easing, CSS transitions, animation libraries), and look at version history if the person means an older version.
- **How it's triggered.** A loop that runs forever (breathing, idle, loading) or a play that happens once per event (tap, select, appear). This decides `KIND` in the template.
- **The product's look.** Background, ink and accent colours in light and dark mode, so the preview looks like the product rather than like the tool.

If the person is vague ("make it feel alive"), propose two or three concrete parameter ideas and build the first version anyway: a page they can react to is worth more than more questions.

## 2. Model the motion

Turn the motion into a small set of parameters. Aim for the fewest controls that still let the person reach what they want: about 6–20, in 2–6 groups, ordered by impact (timing and curve first, flourishes last). `references/motion-models.md` lists common models and the controls each one needs: timing and curves, loops, layers and lag, springs, stagger, state changes, gestures, and spinners and progress. Read it when choosing controls.

Good parameters:

- **Mean something to a designer:** "Peak size 1.2×", not "k2 0.2".
- **Have honest ranges:** the default sits roughly mid-slider, and the range covers "too little" to "too much", so the person can find the edge.
- **Map one-to-one to code:** each one turns into a CSS value, a spring setting, or a constant in the codebase. If a control can't be applied back, it doesn't belong.
- **Show units:** ms, px, °, ×, %.

Set two objects: `ORIGINAL` (exactly what ships now) and `START` (where New begins: usually Original with the new idea switched on at moderate values). Reset returns to `START`.

## 3. Build from the template

Copy `assets/template.html` and edit only **section 1** at the top of its script, unless something genuinely needs more:

- `SUBJECT` and `KIND`:
  - `"trigger"` plays once per Replay, and Auto-play repeats it every `AUTO_EVERY` ms.
  - `"loop"` runs forever. Replay restarts both panes together, and Auto-play hides itself. A loop can delete `AUTO_EVERY` and `length`.
- `HOLD` (optional, for press animations such as buttons, keys and cards): the finger-down time in ms for Replay and Auto-play. With it set, people can press and hold a preview to feel the press, and release when they like. `draw`, `length` and `caption` get the hold time as an extra argument (`Infinity` while someone is still holding), and the panes say "finger down" meanwhile.
- `ACTUAL_SIZE`: `[width, height]` in px adds a row under each pane showing the subject at its real size, drawn by the same `build` and `draw`. Use it for anything small (icons, spinners, controls), because motion that reads well enlarged can be too busy or too subtle at real size. Draw the subject in real pixels (its `viewBox` the same size as `ACTUAL_SIZE`), so the row is exactly 1:1. Set it to `null` for large subjects.
- `COLORS`: the subject's colours in the product, for light and dark. Each name becomes a CSS variable (`accent` becomes `var(--c-accent)`), `ink` is also `currentColor`, and `bg` sets the preview's background to the surface the subject sits on. Add as many as the subject needs (track, badge, shadow). Take them from the product's code. If the product has no dark theme, or you can't find it, repeat the light colours and say so when you share the page.
- `ORIGINAL`, `START` and `CONTROLS`:
  - Control types are `range`, `curve`, `seg` (a choice; the demo's "Fill appears" shows the shape) and `toggle`.
  - Labels are copied as "group: label value", so don't repeat the group name in a label ("Release: Mode spring", not "Release: Release with spring").
  - `needs` greys a control out while it has no effect. It's either a toggle's key (`"ringOn"`) or a test on the values (`P => P.longest > P.shortest`). Grey out rather than hide, so the panel doesn't jump. Greyed-out controls are left out of the copied values, because they don't apply.
- `build(svg)`: draws the subject once per pane and returns the parts that move. Split artwork into the layers that move separately (body, face, ears; pill, icon, badge), each in its own `<g>`, with `transform-box: fill-box` where it rotates or scales around its own centre.
- `draw(nodes, P, t)`: sets transforms and opacities for time `t` in ms. Use `bez(P.curve)(progress)` for curves. Original and New both run through the same `draw`, so a difference on screen is always a difference in values.
- `length(P)` (triggers only), and the optional `caption(P, t)` (for example the current phase of a loop) and `onTap()`. Tapping a preview always replays it. `length` and `caption` run every frame, so cache anything slow, such as a spring's settle time.

Drawing tips:
- **Class names are free:** the page's own styles stop at the drawing, so a part can be called `btn` or `label` without picking up the tool's look.
- **Ids must be unique:** `build` runs once per preview, up to four times, so give every `id` (filters, clip paths, gradients) the suffix from `idx()`: `<filter id="shadow${idx()}">`.
- **CSS shadows in SVG:** `box-shadow: X Y B color` is `<feDropShadow dx="X" dy="Y" stdDeviation="B / 2" flood-color="color">`. Give the filter room (`x="-50%" y="-50%" width="200%" height="200%"`) and `filterUnits="userSpaceOnUse"` if the shape scales.
- **Text in a pill or button:** draw the label with `<text text-anchor="middle" dominant-baseline="central">` in the product's font, measure it once with `getComputedTextLength()` after `build`, and size the pill from that plus the CSS padding.

Section 2, the engine, gives you Undo and Redo, Reset, Copy values, the curve editor (drag, with Shift to keep handles straight), the speed control (1×, ½×, ¼×, ⅒×), the light and dark preview, a resizable panel and the phone layout.

The page follows a small, calm design system: monochrome UI, one blue for actions, Roboto Mono, a floating settings panel and a square preview. `references/design.md` has the rules, so read it before adding any new kind of control. Keep the colours of the subject itself as the product's own (`--app`, `--appink`, `--accent` in the template), because judging motion in the wrong colours misleads.

When the subject needs a different layout (a tab bar is wide, a screen transition is tall), change the panes inside `.square`, not the rest of the page. For example: enlarged view on top, actual size below, divided by the same 1 px line as the panes.

## 4. Check, then share

Open the page in a real browser (Playwright if available) before handing it over:

- no script errors (a failed Google Fonts request when offline isn't one: the page falls back to a system monospace font);
- Original matches what ships today;
- each control visibly changes New;
- Undo, Reset and Copy work;
- light and dark previews look right;
- no horizontal scrolling at 390 px.

Tips for automated checks:
- **Collapsed groups:** some start collapsed, so open a group before clicking its controls.
- **Theme switch:** the preview background fades for 150 ms after Light app / Dark app, so wait about 200 ms before a screenshot.
- **Test hook:** `window.playground` exposes `values()` and `text()` (New's values, and the copied text), `set(key, value)` (change a value as if by its control), `setTime(ms)` (jump the clock), `setHold(ms)` (the finger-down time of the next play) and `pause(on)` (freeze it).
- **Matching Original to the real code:** render the real component in a page, freeze its animations with `el.getAnimations().forEach(a => { a.pause(); a.currentTime = ms; })` (for CSS transitions, trigger the state first, such as adding the class that `:active` would apply), and compare its computed `transform`, `opacity` or `box-shadow` with `playground.pause(true); playground.setTime(ms)` at a few moments, such as 25 %, 50 % and 75 % of the duration.

Take a screenshot mid-animation; static frames hide most motion bugs.

When you share it, mention anything the code didn't settle and the person should confirm, such as a size that depends on page-wide CSS, or colours that are hard-coded for light mode only. Then share it the way the environment allows: publish it as an artifact or page if that's available, otherwise give the file. In the message, say what Original is, what each group controls, and how to send values back.

## 5. Apply copied values

The Copy values text is one line per group:

```
subject Like button
timing: duration 320 ms, curve cubic-bezier(0.34, 1.56, 0.64, 1)
pop: peak size 1.25×, fill delay 60 ms
```

When the person pastes this back:

1. **Update the playground's `START`** to these values, so the page opens where they left off.
2. **Apply them to the real code**, mapping each line to its constant. `references/motion-models.md` has the usual mappings (CSS transitions and keyframes, Web Animations, React animation libraries, Android, iOS). Keep the values in one clearly named place in the code, such as a `motion.ts` or `motion.py` file, rather than scattered literals, so the next round is a one-file change.
3. **Check it in the running product**, not just the playground, and say plainly where the product can't match exactly. For example, a platform without curve support may need the nearest built-in curve. Say so, rather than silently approximating.

If several items share one animation, like a set of characters or icons, keep one `START` per item and add an item picker to the toolbar. The person tunes each in turn and pastes values per item.

## Attribution

Every page made with this skill carries one comment in its `<head>`: `Motion playground template, from the motion-playground skill by Anastasiia Kucherenko.` Use the author from this file's metadata. Leave it in place and don't add visible credits unless the person asks.
