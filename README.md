<h1>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
    <img alt="finesse" src="assets/logo-light.svg" height="64">
  </picture>
</h1>

UI/UX craft skills for Claude Code.

AI-built interfaces work, but they tend to look and move the same. finesse gives Claude names and build notes for the small details that make an interface feel made with care.

## What's inside

| Skill | Use it for |
|---|---|
| `ui-transitions` | 41 named micro-interactions (toggle squash, dark-mode wipe, hold to confirm, number odometer, gooey plus reveal, error shake, fly to cart, delete collapse and more), each with how to build it |
| `ui-animation-principles` | Disney's 12 animation principles applied to UI, timing by frequency of use, easing and duration tokens, avoiding the "AI look" |
| `ux-laws` | Fitts, hit areas, Hick, Miller, Doherty, Postel, Jakob and staging, plus patterns that get missed (forgiving search, labelled icons, recently viewed), with a review checklist |
| `app-navigation` | 10 alternatives to the default mobile tab bar |
| `ui-polish` | 10 small visual details: tabular numbers, optical centring, concentric radius, alpha borders, layered shadows, balanced headings, scroll edge fades, tactile presses and more, plus a list of AI tells to cut (filler badges, stray italic words, decorative mono, mock product art) |

Claude reads a skill only when the task calls for it. The five short descriptions add about 600 tokens to a session.

### Comes with Modern Web Guidance

Installing finesse also installs [Modern Web Guidance](https://github.com/GoogleChrome/modern-web-guidance), from the Chrome, Edge, Firefox and MDN teams. finesse covers how an interface looks, moves and behaves; Modern Web Guidance makes sure it's built with today's native browser features (dialogs and popovers, anchor positioning, View Transitions, container queries, form validation, speed and accessibility) instead of old patterns and heavy JavaScript. In the Chrome team's own tests, Claude Code went from 54% to 93% on 229 web tasks with it.

It adds about 450 tokens to a session and calls `npx modern-web-guidance` when it looks up a guide (Node.js 22 or later). It sends anonymous usage data by default; to turn that off, put `{ "telemetry": false }` in `~/.mwgrc`. It is Google's project under the Apache 2.0 licence and updates from their repository, not this one.

## Install

In Claude Code:

```
/plugin marketplace add matheusslg/finesse
/plugin install finesse@finesse
```

Using another agent? Copy any folder from `skills/` into that agent's skills directory, and install Modern Web Guidance with `npx modern-web-guidance@latest install`.

## Use

Build UI as usual and Claude picks the right skill. Or ask for it: "polish this settings page with finesse", "review this screen against the UX laws".

## Does it help?

Same prompt (a small project-settings page), same model, with and without finesse:

- **Without:** solid basics (fades, a rolling counter, a menu that opens from its corner) and 40 px tap targets.
- **With:** 10 named patterns (dark-mode wipe, toggle squash, hold to confirm on delete, button to progress, checkmark draw, number odometer and more), 44 px targets, one primary action per screen.

## Related skills

finesse covers motion, interaction details and UX rules. For overall visual direction, pair it with:

- [Taste Skill](https://github.com/Leonxlnx/taste-skill): reads the brief and picks a real design direction instead of the generic website.
- [Impeccable](https://github.com/pbakaus/impeccable): commands like polish, audit and critique to pull a UI away from the defaults.
- [Frontend Design](https://github.com/anthropics/skills): Anthropic's skill, which names the common AI design defaults.
- [Hallmark](https://github.com/Nutlope/hallmark): builds pages from design themes and checks them in a browser for AI tells.

Also recommended by Sergio Cardenas (@designbysergio): canvas-design (posters), GSAP skills (animation), Emil Kowalski's design engineering skill (interaction details) and Three.js skills (3D).

## Credits

The pattern names and ideas come from short videos by these creators. Descriptions and build notes are rewritten.

- David Feldman (@theecommguy)
- Charles Liu (@charles.unemployed), with transitions inspired by Jakub Antalik
- Arshan Adili (@arshan.adili)
- Lucas Montano (@lucasmontano)

Built on *The Illusion of Life* (Frank Thomas and Ollie Johnston), *Laws of UX* (Jon Yablonski), userinterface.wiki (Raphael Salaja) and Emil Kowalski's work on interaction design.

## Contributing

Pull requests are welcome. To add a pattern, put a row in the matching skill's table with what the user sees, how to build it, and its source.

## License

MIT
