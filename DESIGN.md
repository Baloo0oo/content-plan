# Design: BA10 planner, look A (dark, lime)

Approved 18 Dec 2026 from three mockups. Every screen follows this file.

## Colour
| Token | Value | Use |
|---|---|---|
| `--bg` | `#0b0b0c` | Page |
| `--card` | `#161618` | Cards, bottom menu |
| `--card2` | `#1f1f22` | Inputs, rows inside cards, today's row |
| `--line` | `#2a2a2e` | Dividers, input borders |
| `--ink` | `#f2f2f2` | Text |
| `--mute` | `#9d9da3` | Secondary text (6:1 on card) |
| `--acc` | `#c6ff3d` | The one accent: main button, selected tab, done, today, the client-goal card |
| `--accink` | `#0d0d0d` | Text on lime |
| `--bad` | `#ff6b5e` | Missed, the weak funnel step, short watch time |
| `--good` | `#4ade80` | Up vs last week |

Lime is used once or twice per screen, never as body text on dark for long runs. No gradients, no glass, no glow.

## Type
- Display: **Archivo 800**, tracking -0.02em. Page titles 32px, big numbers 28–40px, card titles 19px.
- Body: **Inter** 400/500/600, 16px/1.5; small text 13–14px. Arabic falls back to **Cairo**.
- Numbers use tabular figures.

## Shape and space
- Radius: cards 18px, buttons and inputs 12px, chips 99px.
- Spacing: 4 / 8 / 12 / 16 / 24 / 32. Cards pad 16px, 12px apart.
- Depth: flat. Cards separate by colour, not shadow.

## Parts
- **Main button:** lime fill, dark text, 52px tall, 600 16px Inter. Secondary: card2 fill, line border.
- **Today's post card:** card with a 1.5px lime border; the only bordered card on the screen.
- **Chips / status:** pill, 12px 600. Done = lime on lime 12% tint; missed = red on red 12% tint.
- **Lists:** rows split by 1px `--line`, not cards inside cards.
- **Bottom menu (phone):** solid card colour, icon over label, selected = lime. Desktop: top bar.
- **Checkbox:** 32px rounded square; ticked = lime fill.
