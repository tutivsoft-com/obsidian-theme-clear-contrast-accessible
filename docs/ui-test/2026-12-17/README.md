# Keyboard focus and palette checks, 17 December 2026

[Ten synthetic views of 3.8.4](states.webp) show the two palettes. Each row pairs a light view with a dark view.

| Light | Dark |
| --- | --- |
| Reading with resolved and missing links | Warning and error callouts |
| Selected editor text at 390 px | Active tab and file |
| Command input and selected result | Selected menu row |
| Settings button and checked box | Primary header action |
| Warning action in a dialog | Warning action in detached settings |

## What changed

The previous contrast test assumed that warning buttons received the primary button outline. A standalone `button.mod-warning` instead inherited the neutral control outline. The inset line was difficult to distinguish from the red fill.

| Inset outline against warning fill | Light | Dark |
| --- | ---: | ---: |
| Root 3.8.2 | 1.19:1 | 1.14:1 |
| Unpublished 3.8.4 | 7.44:1 | 9.74:1 |

To reproduce, place a warning button inside a `.modal` on a `body.theme-light` or `body.theme-dark` page. Load the host stylesheet followed by the theme. Tab to the button and compare computed outline and background colors using relative luminance. This measures the inset line independently of the host's outer shadow. The [earlier app results](../2026-11-24/README.md) cover a different host and dialog.

Run `python -B -m unittest discover -s tests` from the repository root. All eight checks passed on the [candidate](../../../next-release/theme.css). The new [regression](../../../tests/test_theme.py) failed in all five scopes before the fix.

## Browser coverage

An offline Playwright fixture rendered each view in both palettes with each stylesheet in Chromium 151.0.7922.34. All 40 combinations completed. The fixture used the installed Obsidian 1.15.0 base CSS with synthetic markup and layout overrides for isolated panels. It followed a local fragment link, selected editor text, entered a command query, hovered a menu row, toggled a checkbox and moved focus with Tab and Shift+Tab. It checked computed underlines, borders, mobile padding, active indicators and button focus. The root warning ratios above are baseline failures against the 3:1 target.

The base CSS predates the supported minimum of 1.15.1. These browser checks establish fixture behavior only. Native Obsidian, vault operations, real command execution, mobile devices and assistive technology remain unverified in this run.
