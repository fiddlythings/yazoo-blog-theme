# Yazoo Bikes — Micro.blog theme

A custom Hugo theme for [Micro.blog](https://micro.blog), in Yazoo's identity:
single column, full-width stacked photos, [Fraunces](https://fonts.google.com/specimen/Fraunces)
display type, burnt-orange (`#cb5e28`) accents, and two categories — **Travel**
and **Field Notes**. Built to follow the `ronsbikesblog.com` model: big photos
carry the story, the prose gets out of the way.

Source of truth lives in the private `yazoo` repo under `specs/002-blog/`. This
repo is the installable theme only.

## Install on Micro.blog (custom theme)

Requires a paid Micro.blog plan (custom themes are a paid feature).

1. **Design → Custom theme**, create / open a custom theme (e.g. `yazoobikes`),
   and when prompted, **clone from GitHub** using this repo's URL:
   `https://github.com/fiddlythings/yazoo-blog-theme`
2. Back on **Design**, pick this custom theme and **Update Design**.
3. Set **Hugo version 0.158** (or current recommended) — the theme uses an image
   render hook that needs Hugo ≥ 0.62.
4. **Travel** and **Field Notes** are Micro.blog *categories*: create posts with
   those categories and the nav filters to them.

### Self-contained CSS (no "Edit CSS" paste needed)

The design system lives in **`static/css/yazoo.css`** and is linked explicitly from
`layouts/partials/head.html`. It is deliberately **not** named `custom.css`: on
Micro.blog, `/custom.css` is the user's editable **Edit CSS** override slot (empty
by default) and shadows a theme's `static/custom.css`. Serving our own
`css/yazoo.css` means a theme update ships the styling — nothing to paste. The Edit
CSS slot remains available for per-site tweaks (it loads after, so it wins).

### A note on binary assets (font, logo, banner)

The theme bundles its font and images under `static/` (`static/fonts/Fraunces.woff2`,
`static/img/yazoo-bikes-lockup.svg`, `static/img/header.png`); Micro.blog serves
these from the cloned theme (verified live 2026-12-02). If a future clone does not,
upload them under **Posts → Uploads** and reference by URL instead.

## Structure

- `layouts/` — templates (feed, single post, category term pages, masthead, footer).
- `static/css/yazoo.css` — the design system (CSS custom properties; brand orange is one edit-point).
- `static/fonts/` — Fraunces (SIL OFL 1.1, no Reserved Font Name) + its license.
- `static/img/` — outlined `yazoo-bikes-lockup.svg` wordmark + `header.png` banner.
- `plugin.json` / `theme.toml` — Micro.blog plug-in + Hugo theme metadata.

The Micro.blog head contract (rel=me, IndieAuth, micropub, webmention, etc.) is
**not** reproduced here — the theme delegates to the platform's own
`microblog_head.html` (from the built-in Blank base) via template fallback, so it
always carries the current contract.

## Licensing

- Theme code: MIT (`LICENSE`).
- Fraunces: SIL OFL 1.1, no Reserved Font Name (`static/fonts/Fraunces-License.txt`) — redistributable.
- The "Yazo" brand typeface is **never** shipped (it carries a Reserved Font Name);
  the wordmark is an outlined SVG.
