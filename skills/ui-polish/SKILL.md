---
name: ui-polish
description: Use when building or reviewing an interface that works but looks slightly off or cheap - numbers that jiggle as they change, icons that look off-centre, nested rounded corners that look wrong, grey borders that clash with coloured backgrounds, flat or fake-looking shadows, headings with one lonely word on the last line, scroll rows cut off with hard edges, buttons that only change colour when pressed - or when a page looks generic, templated or AI-made (filler badges, stray italic words, decorative mono, mock product art, vague headlines), or when asked to polish or refine visual details.
---

# UI polish: small visual details

## Overview
Ten static details that separate a careful interface from a generated one. Each is a line or two of CSS. Apply every one that fits the elements on screen; they don't compete with each other.

## Quick reference

| Detail | The problem | The fix |
|---|---|---|
| Tabular numbers | Changing numbers (timers, prices in a column, counters, scores) shift width as digits change | `font-variant-numeric: tabular-nums` on numbers that update or line up in columns; not on prose |
| Optical centring | A play ▶ (or other lopsided icon) centred by its box looks pushed left | A ▶'s mass sits on its flat left side, so move it right, toward its point: about 6–10% of the icon's width (`translateX(8%)`). Same idea for other lopsided icons: centre the mass, judged by eye, not the bounding box |
| Concentric radius | A rounded element inside a rounded container with the same radius makes the gap look uneven at the corners | Inner radius = outer radius − padding − the container's border width (never below 0): `border-radius: max(0px, calc(var(--r-outer) - var(--pad) - var(--border, 0px)))` |
| Alpha borders | Solid grey borders look pasted on as soon as the background has colour | Borders as translucent black or white: `rgb(0 0 0 / .1)` on light, `rgb(255 255 255 / .1)` on dark, so they take on the colour beneath. On an element with its own background add `background-clip: padding-box`, or the border tints over that background instead of the page |
| Layered shadows | One big blurry shadow looks fake | 3–4 faint shadows, each with more offset and blur: `0 1px 1px rgb(0 0 0/.05), 0 2px 4px rgb(0 0 0/.05), 0 8px 16px rgb(0 0 0/.06), 0 16px 32px rgb(0 0 0/.06)`; on a saturated background use a darker shade of that background's hue instead of black, at higher alphas (~.08–.12) |
| Balanced headings | A heading wraps with one lonely word on its last line | `text-wrap: balance` on headings and short multi-line text; `text-wrap: pretty` on paragraphs |
| Menus from the trigger | A menu appears out of nowhere | Scale it from the button that opened it: `transform-origin` on the trigger's side (e.g. `top right`), `scale(.95)` + `opacity:0` → 1 in ~150 ms (more in finesse:ui-transitions, "origin-aware menu") |
| Ease-out motion | Linear movement feels robotic | Start fast, land soft: `cubic-bezier(.22, 1, .36, 1)` for things arriving (finesse:ui-animation-principles) |
| Scroll edge fade | A horizontal row cut by a hard edge looks broken, and people miss that it scrolls | `mask-image: linear-gradient(to right, transparent, #000 24px, #000 calc(100% - 24px), transparent)` on the scroller; fade only the side that has more content when you can (toggle with the scroll position) |
| Tactile press | A button that only changes colour doesn't feel pressed | `:active { transform: scale(.96) }` with a ~100 ms transition, plus a faint top highlight `box-shadow: inset 0 1px 0 rgb(255 255 255 / .2)` on filled buttons |

## Cut the AI tells
Generated pages share the same habits. Before you call a page done, fix each one that is there.

| Tell | Fix |
|---|---|
| Filler badges ("New", "✨ AI-powered", "Beta" pills above the headline) | Delete them unless the badge states a real, current fact the visitor needs |
| Redundant labels (an eyebrow that repeats the heading, "Features" above a features grid) | Drop any label that says what the content already shows |
| One random word in the headline set in italic or another font | One style for the whole headline; emphasise with wording |
| Monospace as decoration | Mono only for code, terminal output, keys and tabular data |
| Mock UI, blobs or stock art where the product should be | Show the real product (a screenshot or a working demo) and make the main feature the largest thing on the page |
| Generic headlines ("Build faster", "The future of work") | Say what it does and for whom, with a concrete noun or number |
| The call to action lost among equal buttons | One emphasised call to action per section, in the accent colour; controls inside a product demo stay secondary |
| No accent colour, or several | One accent colour for actions and the few things that matter; status colours (success, warning, error) and neutrals don't count |
| Mixed icon sets, stroke widths and sizes | One icon set, one stroke width, one size per context |
| Decoration on everything (glows, gradients, borders, shadows) | Keep only what carries meaning; depth for what is interactive or on top |
| Low-contrast grey text | Body text at least 4.5:1, large text 3:1 |
| Actions that wait in silence | A loading state for anything that waits and short feedback when it finishes (finesse:ui-transitions) |

## Rules
- Keep `:focus-visible` outlines; polish never removes them.
- The press scale is movement: under `prefers-reduced-motion: reduce` keep the colour change and drop the scale.
- Fades on scroll edges must not hide the first or last item when the row is scrolled to its end.
- Contrast still has to pass after alpha borders and tinted shadows.

## Common mistakes
- `tabular-nums` on body text (it widens the 1s and looks gappy).
- Concentric radius with the padding forgotten when the padding changes per breakpoint: derive both from variables.
- Black shadows on a saturated background: they turn muddy; tint them.

## Sources
- Ideas from David Feldman (@theecommguy on Instagram): "10 niche design hacks" (Nov 2026).
- "Cut the AI tells" from Charles Liu (@charles.unemployed on Instagram): "20 ways to unslop AI designs" (Nov 2026).
- Descriptions and build notes are our own.
