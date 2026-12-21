---
name: ux-laws
description: Use when laying out or reviewing screens, forms, menus, buttons and flows, deciding target sizes, how many options to show, response times or input handling, building search results or icon buttons, or when a UI feels slow, crowded, hard to tap, confusing or unfamiliar.
---

# UX laws

## Overview
Well-known rules about how people use interfaces. Check each screen you build or review against the table.

## Quick reference

| Law | Rule | Apply it |
|---|---|---|
| Fitts's law | Time to hit a target falls as it gets larger and nearer | Main action large and near the thumb or pointer; a full-width "Got it", not a tiny × |
| Bigger hit areas | The tappable region may extend beyond the visible shape | At least 44×44 px hit area; pad small icons or extend with an inset `::before` |
| Hick's law | Decision time rises with the number of options | Cut menus to what matters (e.g. 9 → 3); put the rest under "More" |
| Miller's law | Working memory holds roughly seven items | Group long forms and settings into sections; split numbers like `1234 5678` |
| Doherty threshold | Feedback under ~400 ms keeps people in flow | Show feedback at once; optimistic updates; skeleton if loading takes longer |
| Postel's law | Be liberal in what you accept, strict in what you return | Accept spaces, dashes, any case in phone, card and code fields; normalise them yourself |
| Jakob's law | People spend most of their time in other products and expect yours to behave the same way | Standard places for search, settings, back and cart; standard gestures |
| Stage the focus | Emphasis only works when it is scarce | One primary action per screen; dim the backdrop behind dialogs |
| Frequency of use | Animation should shrink as usage grows | Everyday controls respond instantly; save flourishes for rare moments |

## Patterns that get missed

| Pattern | What it fixes | How to build | Law |
|---|---|---|---|
| Forgiving search | A typo returns nothing | Match with typo tolerance (1 edit for words of 4–7 letters, 2 for longer), ignoring case, accents and plurals; head the results "Results for *sneakers*" with a "Search for *snekers* instead" link; never an empty page | Postel |
| Icons need labels | People guess what an icon does | A short visible text label beside or under icons in navigation, headers and toolbars; an `aria-label` or tooltip alone isn't enough (touch has no hover) | Jakob |
| Recently viewed | An item someone looked at is hard to find again | A row of the last 4–8 items, kept in `localStorage`, one tap back; wherever people browse: product pages, search results, the empty cart | Miller (recognition over recall) |

## Review checklist
1. Can the main action be hit fast with a thumb, and is every target at least 44×44 px?
2. Is any menu or choice list longer than it needs to be?
3. Does every action give feedback within 400 ms?
4. Do inputs accept the formats real people type?
5. Is there one clear focus per screen?
6. Does anything work differently from what people know from other apps, without a good reason?
7. Does search survive a typo, does every icon have a visible label, and can people get back to what they just viewed?

## Common mistakes
- Icon buttons with a 24×24 hit area.
- Spinners with no instant feedback first.
- Rejecting input over formatting ("use digits only").
- Several equal-weight primary buttons on one screen.

## Sources
- Jon Yablonski, *Laws of UX* (lawsofux.com).
- Selection prompted by David Feldman (@theecommguy) and Charles Liu (@charles.unemployed) on Instagram (Nov 2026).
- Patterns that get missed from David Feldman, "10 design tips for better UX and UI" (Dec 2026); build notes are our own.
