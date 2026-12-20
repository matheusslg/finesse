---
name: ui-transitions
description: Use when building or polishing interactive UI elements (toggles, buttons, tabs, menus, lists, toasts, counters, loading states, carousels, likes, deletes, search) and the result works but feels flat, generic or AI-made, or when asked for micro-interactions, transitions, or a more premium, high-craft feel.
---

# UI transitions: named micro-interactions

## Overview
AI-built interfaces leave these details out unless someone names them. Each pattern has a name, what the user sees, and how to build it. For each element you build, look up its row and use the pattern that fits. One or two well-made moments per screen beat ten.

## Quick reference

| Element | Pattern | What the user sees | How to build |
|---|---|---|---|
| Toggle switch | Toggle squash | The knob elongates mid-travel and settles back into a circle | Keyframes on the knob: `scaleX(1)` → `scaleX(1.3)` mid-slide → `scaleX(1)`, spring-like ease |
| Theme toggle | Dark-mode wipe | The new theme expands outward in a circle from the toggle | `document.startViewTransition()`; turn off the default crossfade (`::view-transition-old(root), ::view-transition-new(root) { animation: none }`); animate `::view-transition-new(root)` `clip-path: circle(0px at X Y)` → `circle(Rpx at X Y)`, X/Y = toggle centre, R = `Math.hypot(max(X, innerWidth-X), max(Y, innerHeight-Y))`; instant swap as fallback |
| Danger button | Hold to confirm | Pressing and holding fills the button; releasing early empties it | `pointerdown` starts a fill (`scaleX` 0→1, ~1.2 s linear); release before full drains it back; act at 100%; same with held Space/Enter; keep the label readable (translucent fill, or a second label clipped by the fill) |
| Primary CTA (pointer devices) | Magnetic button | The button drifts toward the pointer, the label a little further | Within a radius, translate button by ~0.2× cursor offset and label by ~0.35×; spring back on leave |
| Tabs, segmented control | Tab pill glide | The indicator stretches toward the new tab, then its tail follows | Animate the pill's left and right edges separately; the leading edge starts first, the trailing edge ~60 ms later |
| Loading → content | Skeleton handoff | The loading shimmer's last pass uncovers the real content | Keep the skeleton; final shimmer sweep doubles as a `mask-image` that uncovers the content; no hard swap |
| Submit, upload | Button to progress | The button morphs into a progress bar and back again | Morph the same element (width, radius) into a bar, fill it, morph back with a ✓ |
| Menu, popover | Origin-aware menu | The menu scales out from its trigger | `transform-origin` = trigger side (e.g. `top right`); `scale(.95)`+`opacity:0` → 1 |
| Search icon | Search expand | The magnifier opens out into a text field and moves to its edge | Animate input width from the icon's spot; icon slides to the field's left edge; focus at the end |
| Drag value bubble | Velocity tilt | The value bubble tilts in proportion to drag speed | `rotate = clamp(velocityX * k, -15deg, 15deg)`; spring to 0 when still |
| Like | Liquid heart | The heart fills with liquid that wobbles before going still | Clip a wavy fill inside the heart SVG; rise from bottom, overshoot, settle |
| Counter | Number odometer | Digits scroll vertically to their new value | Each digit is a 0–9 column; `translateY` to the target digit; small stagger per digit; fade digit columns in/out when the digit count changes (9 → 10); real number in `aria-label` |
| Headline | Text decode | Random characters cycle and settle into the final text | Random glyphs per character, lock left→right; fixed-width spans so layout doesn't jump; real text in `aria-label` |
| Sortable list | Drag lift | The picked-up card rises with a deeper shadow while other items make room | On drag: `scale(1.03)` + bigger shadow; siblings move with FLIP transforms |
| Avatar group | Avatar fan-out | Overlapping avatars separate on hover | Negative-margin overlap → 0 on hover, small stagger |
| Notifications | Toast stack | Notifications rest as a compact stack and open into a list on hover | Older toasts: `translateY(-8px*n) scale(1-.05*n)`; hover lays them out in full |
| List row (touch) | Swipe actions | Dragging a row sideways reveals actions that grow with the drag | Row `translateX` follows the finger; action widths grow with distance; snap open or closed |
| Success state | Checkmark draw | A ring completes, then the tick is drawn stroke by stroke | SVG `stroke-dashoffset` on the circle, then the tick |
| Carousel | Carousel depth | Off-centre cards recede (smaller, softer); the focused card stays crisp | Non-active cards: `scale(.85)`, `filter: blur(2px)`, lower opacity, driven by scroll position |
| Deleted row | Delete collapse | The removed row shrinks to nothing and its neighbours slide up | Fade the row, then collapse its height (example below); for an added row run it in reverse (`0fr` → `1fr`) |
| Save | Pulse to confirm | A short pulse makes success felt | One `scale(1→1.05→1)` or expanding ring, ~300 ms |
| Card → detail | Expand the same element | The clicked card grows into the detail view | Shared element: `view-transition-name` on the card, or FLIP |
| Icon swap (copy → ✓) | Crossfade with blur | The swap reads as one icon morphing into another | Old icon: opacity 1→0, `blur(4px)`, `scale(.8)`; new icon the reverse; ~180 ms |
| Scroll end | Rubber-band | Scrolling past the end meets elastic resistance, then snaps back | Overscroll offset × decreasing resistance (~0.3); spring back on release |
| Entrance | Reveal with masks | Content is wiped into view instead of faded in | `clip-path: inset(0 100% 0 0)` → `inset(0)`, or a `mask-image` gradient sweep |

## Example: delete collapse
```css
.row { display: grid; grid-template-rows: 1fr; transition: grid-template-rows .25s ease, opacity .15s; }
.row > .inner { overflow: hidden; }          /* grid trick: animates to the real height, no fixed px */
.row.removing { grid-template-rows: 0fr; opacity: 0; }
@media (prefers-reduced-motion: reduce) { .row { transition: none; } }
```
```js
row.classList.add('removing');
// waits for every transition on the row (opacity ends first, height later);
// with reduced motion there are none, so the row is removed at once
Promise.all(row.getAnimations().map(a => a.finished)).then(() => row.remove());
```

## Save button recipe
Real wait → **button to progress**. Done → **checkmark draw** plus one **pulse to confirm**; swap the label with **crossfade with blur**. Instant save → skip the progress bar.

## Rules for all patterns
- `prefers-reduced-motion: reduce` → instant change or a short fade, no movement. Exception: the hold time in hold to confirm and real progress bars keep their duration, because the wait is the point.
- Keyboard and screen readers keep working: hold to confirm also works with held Space/Enter, and a click without a pointer (assistive tech) falls back to a confirm dialog; decoded text and counters keep their real text in `aria-label`.
- Most finish in under 300 ms; hold to confirm and button to progress follow the real duration.
- Frequent actions animate less (REQUIRED: finesse:ui-animation-principles, "frequency of use").
- Magnetic and hover effects are pointer-only; skip them on touch.

## Common mistakes
- Hard swap from skeleton to content.
- Menus scaling from their own centre instead of the trigger.
- Animating `height` between fixed pixel values; use the grid-rows trick.
- Putting every pattern on one screen.

## Sources
Pattern names and ideas from David Feldman (@theecommguy on Instagram): "10 design tips for better UX and UI" and "10 high-craft transitions AI won't give you unless you ask", parts 1 and 2 (Nov–Dec 2026). Descriptions and build notes are our own.
