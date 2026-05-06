# Leapath — Static Site

Modular static architecture, deployable to Vercel / Netlify / any static host.

## Structure

```
/index.html                       — Home page
/css/
  styles.css                      — Design system + components + new modules
  responsive.css                  — Page-level breakpoint refinements
/js/
  main.js                         — Sticky nav, hamburger, scroll-reveal
  forms.js                        — Formspree handler for all forms
  region-selector.js              — First-visit region modal + banner
/pages/
  partnership.html                — Institutional partnership form
  privacy-policy.html
  terms-of-service.html
  data-processing.html
/components/
  navbar.html                     — Reference partial (copy/paste source)
  footer.html                     — Reference partial (copy/paste source)
/assets/
  images/                         — Photos, banners
  logos/                          — Logos
  icons/                          — Reserved
```

## Theme tokens (re-skinning)

Edit semantic tokens in `css/styles.css` `:root` block.

```css
--accent:         var(--c-lavender);   /* primary calm accent */
--accent-strong:  var(--c-magenta);    /* high-energy accent */
--gradient-brand: linear-gradient(135deg, #5B2D9E 0%, #F042FF 100%);
```

Component CSS references only semantic tokens (`--accent`, `--surface`,
`--gradient-brand`, etc.) — never raw hex. Legacy aliases (`--navy`,
`--lavender`, `--teal`) point at the semantic tokens, so existing
component CSS keeps working untouched.

## Region selector

First-visit modal stores the user's choice in `localStorage` under
`leapath.region` (values: `IN`, `EU`, `ME`). The selection is also
mirrored to `<html data-region="…">` so future region-scoped CSS / JS
can react with attribute selectors.

A small JS API is exposed for future region-aware content:

```js
window.Leapath.region.get()              // → 'IN' | 'EU' | 'ME' | null
window.Leapath.region.set('EU')          // programmatic change
window.Leapath.region.open()             // re-open the modal
window.Leapath.region.onChange(fn)       // subscribe to changes
window.Leapath.region.list()             // available regions
```

## Forms

All forms POST to Formspree (`https://formspree.io/f/xkoyrkjl`).
`forms.js` auto-binds to:

- `#contact-form` (home)
- `#partnership-form` (partnership page)
- Any element with `data-leapath-form`

It handles client-side validation, async submission with JSON Accept
header (so Formspree returns JSON instead of redirecting), inline
success / error messaging, and falls back to native form submission on
network failure.

## Components: navbar & footer

`components/navbar.html` and `components/footer.html` are copy/paste
reference partials. To keep deployment dead-simple (no build step), the
home page uses inline copies of these blocks; sub-pages use the
versions from `components/` (with `../` prefixes on links).

If a build step is added later (e.g. Eleventy, Astro), these files can
become real includes with one edit each.

## Local preview

```bash
cd /path/to/leapath
python3 -m http.server 8000
# visit http://localhost:8000
```
