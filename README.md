# finesse

UI/UX craft skills for Claude Code.

AI-built interfaces work, but they tend to look and move the same. finesse gives Claude names and build notes for the small details that make an interface feel made with care.

## What's inside

| Skill | Use it for |
|---|---|
| `ui-transitions` | 25 named micro-interactions (toggle squash, dark-mode wipe, hold to confirm, number odometer, delete collapse and more), each with how to build it |
| `ui-animation-principles` | Disney's 12 animation principles applied to UI, timing by frequency of use, easing and duration tokens, avoiding the "AI look" |
| `ux-laws` | Fitts, hit areas, Hick, Miller, Doherty, Postel, Jakob and staging, with a review checklist |
| `app-navigation` | 10 alternatives to the default mobile tab bar |

Claude reads a skill only when the task calls for it. The four short descriptions add about 400 tokens to a session.

## Install

In Claude Code:

```
/plugin marketplace add matheusslg/finesse
/plugin install finesse@finesse
```

Using another agent? Copy any folder from `skills/` into that agent's skills directory.

## Use

Build UI as usual and Claude picks the right skill. Or ask for it: "polish this settings page with finesse", "review this screen against the UX laws".

## Does it help?

Same prompt (a small project-settings page), same model, with and without finesse:

- **Without:** solid basics (fades, a rolling counter, a menu that opens from its corner) and 40 px tap targets.
- **With:** 10 named patterns (dark-mode wipe, toggle squash, hold to confirm on delete, button to progress, checkmark draw, number odometer and more), 44 px targets, one primary action per screen.

## Related skills

Worth pairing with, as recommended by Sergio Cardenas (@designbysergio): canvas-design (posters), GSAP skills (animation), Hallmark (websites), Emil Kowalski's design engineering skill (interaction details) and Three.js skills (3D).

## Credits

The pattern names and ideas come from short videos by these creators. Descriptions and build notes are rewritten.

- David Feldman (@theecommguy)
- Charles Liu (@charles.unemployed)
- Arshan Adili (@arshan.adili)
- Lucas Montano (@lucasmontano)

Built on *The Illusion of Life* (Frank Thomas and Ollie Johnston), *Laws of UX* (Jon Yablonski), userinterface.wiki (Raphael Salaja) and Emil Kowalski's work on interaction design.

## Contributing

Pull requests are welcome. To add a pattern, put a row in the matching skill's table with what the user sees, how to build it, and its source.

## License

MIT
