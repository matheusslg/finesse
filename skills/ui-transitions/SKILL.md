---
name: ui-transitions
description: Use when building or polishing interactive UI elements (toggles, buttons, checkboxes, form fields and errors, tabs, menus, cards, lists, toasts, counters, loading and AI-working states, carousels, likes, deletes, search) and the result works but feels flat, generic or AI-made, or when asked for micro-interactions, transitions, or a more premium, high-craft feel.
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
| Publish, milestone | Confetti burst | Confetti bursts from the button and a few pieces come to rest on its top edge | ~30 pieces from the button centre, random angle and speed plus gravity (canvas, or spans animated with the Web Animations API); pieces that reach the button's top edge stop there, then all fade; real milestones only, never every click; none with reduced motion |
| Action button with several options | Gooey plus reveal | The options stretch out of the + like liquid, then snap free as separate buttons | Two layers: a blob layer (plain circles under each button) gets the goo filter, `feGaussianBlur` stdDeviation ≈ 10 then `feColorMatrix` `values="1 0 0 0 0  0 1 0 0 0  0 0 1 0 0  0 0 0 20 -9"` (filter with `color-interpolation-filters="sRGB"`); the real buttons sit on top unfiltered, or the filter wipes their icons. Slide circles and buttons out together, ~40 ms stagger; the + (opaque background) rotates into ×; options are real buttons, hidden from tab order while closed |
| Text link, "Learn more" | Arrow open | On hover the `>` grows a shaft and becomes `→` | SVG chevron plus a line; the line's `scaleX` 0→1 with its origin at the chevron's tip side, chevron `translateX(3px)`; on hover and `:focus-visible` |
| Primary CTA (pointer devices) | Magnetic button | The button drifts toward the pointer, the label a little further | Within a radius, translate button by ~0.2× cursor offset and label by ~0.35×; spring back on leave |
| Tabs, segmented control | Tab pill glide | The indicator stretches toward the new tab, then its tail follows | Animate the pill's left and right edges separately; the leading edge starts first, the trailing edge ~60 ms later |
| Loading → content | Skeleton handoff | The loading shimmer's last pass uncovers the real content; or the skeleton blurs into the content in place | Keep the skeleton; final shimmer sweep doubles as a `mask-image` that uncovers the content. Simpler variant, blurred cross-fade: content goes from `opacity:0; filter: blur(8px)` to crisp while the skeleton fades out in the same spot. Never a hard swap |
| Loading text (AI working) | Shimmer text | A soft band of light sweeps across the words | `background: linear-gradient(90deg, muted 35%, strong 50%, muted 65%)`, `background-size: 250%`, `background-clip: text; color: transparent`; animate `background-position` 100% → 0 (left to right), ~1.6 s linear loop; wide stops give the soft edge; when done, stop and swap to the result text; reduced motion: static muted text |
| AI working (tile, panel) | Organic shimmer | Soft colour glows drift slowly around the tile's edges | 2–3 radial gradients behind the tile with `filter: blur(20px)`, each on its own slow loop (4–7 s, out of phase); the tile sits on top with a small inset so only the edges glow; reduced motion: one still glow |
| Card (pointer devices) | 3D tilt | The card tilts toward the pointer and a glare follows it | `transform: perspective(800px) rotateX(…) rotateY(…)`, up to ±8deg from the pointer's offset from centre; a radial-gradient glare layer positioned at the pointer (`mix-blend-mode: overlay`); ease back to flat on leave |
| Photo stack | Card stack hover | The stacked cards fan out and overshoot a little before settling | Hover sets each card's `rotate(±n·6deg) translateX(±n·30%)`; spring ease such as `cubic-bezier(.34,1.56,.64,1)`; back on leave |
| Submit, upload | Button to progress | The button morphs into a progress bar and back again | Morph the same element (width, radius) into a bar, fill it, morph back with a ✓ |
| Menu, popover | Origin-aware menu | The menu scales out from its trigger; at its best the button itself grows into the menu | `transform-origin` = trigger side (e.g. `top right`); `scale(.95)`+`opacity:0` → 1. Morph variant: the button's box grows into the menu's box (FLIP or a shared `view-transition-name`), and the items fade in after |
| Search icon | Search expand | The magnifier opens out into a text field and moves to its edge | Animate input width from the icon's spot; icon slides to the field's left edge; focus at the end |
| Drag value bubble | Velocity tilt | The value bubble tilts in proportion to drag speed | `rotate = clamp(velocityX * k, -15deg, 15deg)`; spring to 0 when still |
| Like | Liquid heart | The heart fills with liquid that wobbles before going still | Clip a wavy fill inside the heart SVG; rise from bottom, overshoot, settle |
| Like | Like burst | Small particles scatter from the heart as it fills | 6–10 dots at even angles plus a little randomness, `translate` outward and fade, ~400 ms; heart `scale(1 → 1.2 → 1)`; only on like, not on unlike |
| Number appears (total, price) | Number pop-in | The digits rise into place one after another | Each digit a span: from `translateY(40%)`, `opacity:0`, `blur(4px)` to rest, ~40 ms stagger left to right; real number in `aria-label` |
| Status text (Processing → Done) | Text state swap | The old words blur away as the new ones come into focus | Both texts in one grid cell; old: opacity → 0 with `blur(6px)`, new the reverse, ~200 ms; if the widths differ, animate the container width too |
| Greeting, heading with subline | Trailing line reveal | The second line follows the first a beat later | Each line from `translateY(8px)`, `opacity:0`, `blur(4px)` to rest; second line delayed ~100 ms |
| Counter | Number odometer | Digits scroll vertically to their new value | Each digit is a 0–9 column; `translateY` to the target digit; small stagger per digit; fade digit columns in/out when the digit count changes (9 → 10); real number in `aria-label` |
| Headline | Text decode | Random characters cycle and settle into the final text | Random glyphs per character, lock left→right; fixed-width spans so layout doesn't jump; real text in `aria-label` |
| Sortable list | Drag lift | The picked-up card rises with a deeper shadow while other items make room | On drag: `scale(1.03)` + bigger shadow; siblings move with FLIP transforms |
| Avatar group | Avatar fan-out | Overlapping avatars separate on hover; the hovered one lifts and its neighbours lift a little too | Negative-margin overlap → 0 on hover, small stagger; hovered avatar `translateY(-6px)`, next ones -3px and -1px, falling off with distance |
| Notification | Toast | It slides in, and leaves faster than it arrived | Enter: `translateY(12px)`, `opacity:0` → rest, ~250 ms; exit ~150 ms; auto-dismiss pauses on hover and focus; `role="status"` |
| Notifications | Toast stack | Notifications rest as a compact stack and open into a list on hover | Older toasts: `translateY(-8px*n) scale(1-.05*n)`; hover lays them out in full |
| Add to cart, save to a list | Fly to target | The item visibly travels to the cart, so the change isn't missed (a badge changing quietly in a corner often goes unseen) | Clone the product image at its on-screen rect, move it to the cart icon in ~450 ms while it shrinks to ~20%: x on an outer wrapper with `linear`, y on an inner one with `cubic-bezier(.4,0,1,1)`, so the path curves; remove the clone, then bump the badge `scale(1 → 1.2 → 1)` and announce the count with `aria-live`; reduced motion: no flight, keep the bump and the announcement |
| Invalid field | Error shake | The field shakes side to side, each swing smaller than the last | Keyframes `translateX` 0 → -8 → 6 → -4 → 2 → 0 px over ~400 ms, `ease-in-out`, restarted on every failed submit, plus red border and message; `aria-invalid="true"` and `aria-describedby` pointing at the message; reduced motion: no shake, colour and message only |
| Search field clear (×) | Input clear with dissolve | The words drop below the field as soft blurred shadows and fade, instead of vanishing | Clear the real value at once (so typing works); copy the old text into an overlay placed exactly over the input's text (same padding, font and line-height, `pointer-events: none`), one span per word; each word `translateY(10px)`, `blur(4px)`, `opacity:0`, ~250 ms with ~30 ms stagger; reduced motion: instant |
| Checkbox | Check draw | Checking draws the tick instead of popping it in | Box fills first, then the tick path: `stroke-dasharray` = path length, `stroke-dashoffset` length → 0, ~200 ms; a real `<input type="checkbox">` stays underneath |
| List row (touch) | Swipe actions | Dragging a row sideways reveals actions that grow with the drag | Row `translateX` follows the finger; action widths grow with distance; snap open or closed |
| Success state | Checkmark draw | A ring completes, then the tick is drawn stroke by stroke; or the check comes into focus from a heavy blur | SVG `stroke-dashoffset` on the circle, then the tick. Blur variant: from `blur(12px) scale(.6)`, `opacity:0` to crisp, ~300 ms |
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
- Exits are faster than entrances (about two thirds of the time): what leaves is no longer needed.
- Loops (shimmer, organic glow) stop when the work is done; never leave them running on a finished screen.
- Frequent actions animate less (REQUIRED: finesse:ui-animation-principles, "frequency of use").
- Magnetic and hover effects are pointer-only; skip them on touch.

## Common mistakes
- Hard swap from skeleton to content.
- Menus scaling from their own centre instead of the trigger.
- Animating `height` between fixed pixel values; use the grid-rows trick.
- Putting every pattern on one screen.

## Sources
Pattern names and ideas from David Feldman (@theecommguy on Instagram): "10 design tips for better UX and UI" and "10 high-craft transitions AI won't give you unless you ask", parts 1 and 2 (Nov–Dec 2026); Charles Liu (@charles.unemployed on Instagram): "20 high craft transitions AI won't do unless you ask" (Dec 2026), inspired by Jakub Antalik's work. Descriptions and build notes are our own.
