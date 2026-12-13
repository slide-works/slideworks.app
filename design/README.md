# SlideWorks design assets

Reference material for anything that should look like SlideWorks: the website, the docs, a social post or a slide.

The palette is **Cobalt**, the default from SW-1 D4 and SW-2 D2; the type is **Plus Jakarta Sans** for headings and **Inter** for body text. The mark is the app store icon: a slide with a second one behind it and a yellow live dot. It comes from the brand kit in [`slide-works/slideworks`](https://github.com/slide-works/slideworks), under `design/brand/`, which also has lockups and the icon at every standard size.

| Path | What it is |
|---|---|
| `brand/favicon.svg` | The mark, copied from the brand kit's `logo/favicon.svg`. `site/favicon.svg` is a copy. |
| `tokens/tokens.css` | Website tokens: colour, fonts, radii and shadows, light and dark. `site/tokens.css` is a copy. |
| `social/og-card.html` | The 1200×630 social card. `social/og-image.png` and `site/og-image.png` are its screenshot. |

## Palette: Cobalt

| Token | Light | Dark | Use |
|---|---|---|---|
| `--color-bg` | `#f4f5f7` | `#0f1424` | Page background |
| `--color-surface` | `#ffffff` | `#171d31` | Cards, bars, inputs |
| `--color-border` | `#dcdfe7` | `#2c3552` | Borders and dividers |
| `--color-text` | `#161b2e` | `#eef1fa` | Body text |
| `--color-muted` | `#59607a` | `#a3abc6` | Secondary text |
| `--color-accent` | `#2f5bea` | `#7f9cff` | Primary actions, links, focus |
| `--color-accent-soft` | `#e6ecfd` | `#1d2a5c` | Selected and hover backgrounds |

The gradient for highlighted headline words is `#2f5bea → #1e3a8a` in light and `#7f9cff → #4f74f5` in dark. The mark has its own `--mark-*` tokens.

## To do

- Put the new mark on the GitHub org's avatar (`png/app-icon-500.png` in the brand kit).
- Replace the live mock-ups on the page with the shipped screens where they differ, once the first release is out.
