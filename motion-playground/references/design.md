# Design rules for the playground page

The template already follows these rules. Read this before adding a new kind of control or changing the layout, so additions look like they belong.

## Principles
- **Monochrome tool, colourful subject.** Greys, white and near-black carry the interface. Blue (`--primary` #0066FF) means "you can act here" or "this is on": the filled button, slider fill and thumb, switch on, focus rings, curve handles. Red (`--error`) only for errors. The subject in the preview uses the product's own colours.
- **The preview is the hero.** A square preview on the right. One calm settings column on the left, ordered by importance.
- **Instant feedback.** Every control updates New while dragging. No Apply button.
- **Everything is reversible.** Undo, Redo, Reset and Copy values sit at the top of the panel. There's one filled (blue) button per view: Copy values.
- **Material 3 feel, monospace voice.** Pill buttons, rounded surfaces, 40–48 px targets, Roboto Mono throughout.

## Tokens
Use the `:root` block in the template as-is: surfaces `#FFFFFF / #F7F7F7 / #EFEFEF / #E3E3E3`, selected `#F0F0F0`, stage `#FCFCFC`, lines `#8E8E8E / #D8D8D8`, text `#111111 / #5E5E5E`. Don't invent new colours, radii, shadows or fonts.

## Shapes and depth
- **Radii:** 4 px for text fields and the snackbar, 8 px for chips and small tiles, 12 px for the panel, preview, cards and menus, 16 px for switch tracks, 20 px for buttons and segmented toggles, 50% for icon buttons.
- **Shadows:** the panel and preview use `0 0 0 1px var(--outline-var), 0 0 24px rgba(0,0,0,.10)`. Menus use `0 0 0 1px var(--outline-var), 0 4px 12px rgba(0,0,0,.22)`.
- **The inset shadow** `--inner` appears only on a selected toggle (a segmented option, a pressed toggle button). Never on fields, menus or plain buttons.

## Components
- **Button:** 40 px tall, 20 px radius, 13 px/500. Filled (blue), outlined, tonal (grey) or text.
- **Icon button:** 40 px circle with a 1 px outline. Icons use the Material Symbols style, filled, 18–20 px.
- **Segmented toggle:** one bordered pill, 38 px tall, 12 px/500 labels, 1 px dividers. Selected is `--sel` plus `--inner`. `role="radiogroup"` with arrow-key support.
- **Slider:** label left (12 px, grey), live value right (12 px, near-black), then the track: 4 px, blue fill, 20 px blue thumb with an 8 px halo on hover.
- **Switch:** 52 × 32. Off is a grey knob, on is a blue track with a white knob.
- **Curve field:** a 120 px editor with draggable handles (Shift snaps to 45°), plus an outlined text field labelled `cubic-bezier`. An invalid value turns the field red with a one-line fix.
- **Group:** a collapsible heading, 14 px/500, with a chevron. The first one or two groups start open.
- **Changed values:** a control's label turns near-black and semibold while its value differs from the start.
- **Snackbar:** bottom centre, dark, 5 s. Red for errors.
- **Scrollbar:** thin and rounded, grey, inset 12 px from the panel's corners.

## Layout
- **Panel:** 440 px plus a 24 px margin, resizable by dragging or with arrow keys, remembered between visits.
- **Stage:** a dotted background `radial-gradient(circle,#D8D8D8 1.1px,transparent 1.6px)` on a 24 px grid.
- **Preview:** `min(100cqw, 100cqh - 128px)` square, with a toolbar above (Replay, Auto-play, item picker) and a bar below (speed, Light app / Dark app).
- **Original and New** sit side by side, separated by a 1 px `--appline` divider. The same divider separates rows inside the preview.
- **At 899 px and narrower:** the preview sits on top and stays sticky, and the panel scrolls underneath. No horizontal scrolling at 390 px.

## Words
Sentence case. Short, direct labels with units. No exclamation marks, no "please". Messages say what happened and what to do next ("Copied. Paste the values to Claude to apply them."). Don't repeat what a label already says.

## Accessibility
Real `<button>` elements, ARIA roles (`radiogroup`/`radio`, `switch`, `separator`, `status`), visible focus rings, full keyboard use, `prefers-reduced-motion` turns off UI transitions, and each preview has `role="img"` with a label.
