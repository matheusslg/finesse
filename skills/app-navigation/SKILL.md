---
name: app-navigation
description: Use when designing or building navigation for a mobile app or mobile web app (tab bars, bottom bars, drawers, headers, back gestures, search placement), or when an app's navigation looks like a plain default tab bar.
---

# App navigation that doesn't look like every AI-built app

## Overview
Most AI-built apps ship the same plain bottom tab bar. These 10 patterns make navigation feel designed. Pick the few that fit the app; don't stack them all.

## Quick reference

| Pattern | What the user sees | How to build | Fits when |
|---|---|---|---|
| Shrinks on scroll | The tab bar shrinks or hides while scrolling down and returns on scroll up | Track scroll direction; scale/translate the bar; restore on up-scroll or at rest | Long feeds and reading screens |
| Floating pill | The tab bar is a rounded pill floating above the content | Inset from the edges, full radius, blur/shadow behind; respect the safe area | Media and content-first apps |
| Grows into a menu | The bar itself expands upward into a menu sheet | Same element animates height and radius into a sheet (shared element) | More destinations than fit in a bar |
| Swipe between tabs | Horizontal swipes page between tabs | Horizontal pager synced with the tab indicator | Peer tabs of equal weight |
| Animated tab icons | Selecting a tab plays a short icon animation | Short icon animation (Lottie/SVG) on select, ≤300 ms | Any tab bar; keep it subtle |
| Search at the bottom | Search lives in the bottom area, within thumb reach | Bottom-anchored field that moves up with the keyboard | Search-heavy apps |
| Push-over drawer | The drawer shifts the main view aside rather than covering it | Translate the main view by the drawer width; drawer slides in alongside | Secondary sections, account, settings |
| Hold for shortcuts | Long-pressing a tab opens quick actions | Long-press menu that scales out from the tab | Power-user actions per section |
| Collapsing title | A large heading condenses into the nav bar on scroll | Large title scales and moves into the compact header, driven by scroll | List and home screens |
| Swipe back anywhere | A back gesture that works across the whole screen, not only the edge | Full-screen horizontal pan gesture that drives the back transition | Deep stacks of detail screens |

## Rules
- Keep the tab count small (Hick's law) and targets at least 44×44 px (REQUIRED: finesse:ux-laws).
- Gestures (swipe between tabs, swipe back anywhere, hold for shortcuts) always need a visible alternative: hidden gestures alone fail discoverability.
- Swipe back anywhere must not fight horizontal content (carousels, sliders); give those priority inside their bounds.
- Respect safe areas and `prefers-reduced-motion`.

## Sources
Pattern list from Arshan Adili (@arshan.adili on Instagram), "10 app navigations that don't feel like AI slop" (Dec 2026). Descriptions and build notes are our own.
