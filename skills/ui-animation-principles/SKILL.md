---
name: ui-animation-principles
description: Use when choosing or reviewing how UI motion behaves (durations, easing, springs, bounce, entrances, exits, feedback), or when animation feels robotic, linear, slow, weightless, over-animated, or the same as every other AI-built app.
---

# Animation principles for interfaces

## Overview
Disney's 12 animation principles (*The Illusion of Life*), applied to app interfaces, plus timing rules. They decide *how* something moves. For *which* named effect to use on an element, see finesse:ui-transitions.

## The 12 principles in UI

| # | Principle | In an interface | Example |
|---|---|---|---|
| 1 | Squash & stretch | Deform on contact and elongate at speed to suggest mass | Button `scale(.97)` on press; toggle knob stretches mid-slide |
| 2 | Anticipation | A brief counter-movement signals the action about to happen | Send icon dips back before flying off |
| 3 | Staging | Lead attention to a single element at once | Dim everything behind a dialog |
| 4 | Pose to pose | Define the key states; let CSS interpolate between them | Transitions/keyframes between states, not per-frame JS |
| 5 | Follow-through | Attached parts overshoot after the main element halts, then come to rest | A magnetic button's label lags behind the button |
| 6 | Slow in, slow out | Accelerate and decelerate; constant speed looks mechanical | `ease-out` to enter, `ease-in` to exit, `ease-in-out` to move; linear only for progress bars and spinners |
| 7 | Arcs | Travel on curved paths, as real objects do | Item flying to the cart: animate x and y with different easings |
| 8 | Secondary action | A minor supporting detail reinforces the main event | Sparkles around "✓ Saved" |
| 9 | Timing | Duration defines character; everyday UI motion stays **under 300 ms** | Micro 100–200 ms, panels 200–300 ms, page-level 300–500 ms max |
| 10 | Exaggeration | Overstate slightly so feedback is noticed | Wrong-password field shakes clearly, not timidly |
| 11 | Solid drawing | Suggest depth and volume in flat surfaces | Card tilt with `perspective`; layered shadows |
| 12 | Appeal | Charm comes from consistent, considered details | Same easing and duration tokens across the whole app |

## Frequency of use
Animation should shrink as usage grows:
- Used constantly (command menu, tabs, typing): ≤100 ms, no flourish.
- Everyday actions (add, delete, open a menu): 150–250 ms, simple.
- Rare moments (first success, onboarding, theme change): up to 500 ms, richer.

## Avoid the AI look
Coding models produce UIs that look alike across projects: the same bounce, the same gradients, the same details. Give each project its own motion personality (calm, snappy or playful) and visual direction, and set those as tokens instead of taking defaults.

Common visual defaults to choose on purpose, not by habit: cream background with a serif display face and a terracotta accent; near-black with a single acid-green accent; newspaper-style layouts with hairline rules; rows of identical rounded SaaS cards; all-caps eyebrow labels and an arrow on every button.

## Starting tokens
```css
:root {
  --ease-out: cubic-bezier(.22, 1, .36, 1);     /* entering */
  --ease-in: cubic-bezier(.55, 0, 1, .45);      /* leaving */
  --ease-in-out: cubic-bezier(.65, 0, .35, 1);  /* moving on screen */
  --dur-micro: 150ms; --dur-small: 220ms; --dur-large: 300ms;   /* page-level moments may go to 500ms */
}
@media (prefers-reduced-motion: reduce) { :root { --dur-micro: 0ms; --dur-small: 0ms; --dur-large: 0ms; } }
```

## Common mistakes
- `linear` or default `ease` on movement.
- 500 ms+ transitions on everyday controls.
- Equal animation on frequent and rare actions.
- Ignoring `prefers-reduced-motion`.

## Sources
- The 12 principles: Frank Thomas and Ollie Johnston, *The Illusion of Life: Disney Animation*.
- Their UI framing was prompted by Charles Liu (@charles.unemployed on Instagram), "20 principles of UX & animation" (Nov 2026), who credits Raphael Salaja's userinterface.wiki and Emil Kowalski (frequency of use).
- AI-built UIs converging on one look: Lucas Montano (@lucasmontano on Instagram), Dec 2026.
- The visual defaults list: Anthropic's frontend-design skill (anthropics/skills), as shown by Simplifying AI (@simplifyinai on Instagram), Dec 2026.
