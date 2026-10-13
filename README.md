# Jalgaon City Municipal Corporation — design prototype

One static page. No build step, no dependencies, no framework.

| File | What it is |
|---|---|
| `index.html` | The prototype site — markup, styles and script in one file |
| `images/logo.png`, `images/logo.webp` | The Corporation's emblem, as supplied |
| `images/favicon.png` | Browser tab icon, cut from the same artwork |
| `images/hero.svg`, `images/photo-1..4.svg` | Placeholders — replace with photographs |
| `netlify.toml` | Security headers and cache policy |
| `robots.txt` | Keeps the prototype out of search engines |

## Deploying

Connected to GitHub, so every push to `main` redeploys. To deploy by hand instead,
drop this folder onto https://app.netlify.com/drop.

## Motion

Three pieces of movement, all of them responses to something the visitor did:

- sections fade up as they are scrolled to, once each, never reversed
- the five city figures count up the first time they come into view
- the schemes row is a slider the visitor drives, with previous, next and dots

Nothing rotates on its own, nothing loops, nothing scrolls by itself, and nothing
can be missed by waiting. Every control is a real button reachable by keyboard.
The whole layer switches off when the operating system asks for reduced motion.
This is what WCAG 2.1 SC 2.2.2 requires and what GIGW 3.0 inherits from it.

## Page weight

About 438 KB over the wire, against the 500 KB ceiling in the tender. Fonts are
roughly 350 KB of that, because Mukta ships one file per weight, so only two
weights are requested. **In production the fonts are self-hosted and subset to
the glyphs actually used** — that cuts them to well under 100 KB and, more
importantly, stops every visitor's IP address being sent to Google, which a
`.gov.in` site should not be doing.

## After it is live

- Rename the site under *Site configuration → Site details → Change site name*.
- Netlify issues HTTPS automatically; nothing to configure.
- Site-wide password protection is a **Pro plan** feature, not free. Until then
  anyone with the link can open the page, so treat the URL as semi-public.

## Two things to leave alone

`robots.txt` and the `noindex` tag. This prototype closely resembles a real
government website and must not appear in search results or be mistaken for the
live `jcmc.gov.in`.

The **संकल्पचित्र नमुना · Prototype** badge in the footer. It is the only thing on
the page telling a reader this is not the live site.

## Replacing the placeholder images

Keep the file names and the dimensions:

| File | Size | Target weight |
|---|---|---|
| `images/hero.svg` → `hero.webp` | 880 × 550 | ≤ 120 KB |
| `images/photo-1..4.svg` → `.webp` | 800 × 600 | ≤ 70 KB each |

Then update the `src` attributes in `index.html`. Export WebP at about 75%.

## Editing

Colours and fonts are CSS custom properties in the `:root` block at the top of
`index.html`, so a theme change is a few lines in one place. All Marathi and
English strings live in the `T` object in the script, one key per string.
