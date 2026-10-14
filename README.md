# Jalgaon City Municipal Corporation — design prototype

One static page. No build step, no dependencies, no framework.

| File | What it is |
|---|---|
| `index.html` | The prototype site — markup, styles and script in one file |
| `images/logo.png`, `images/logo.webp` | The Corporation's emblem, as supplied |
| `images/favicon.png` | Browser tab icon, cut from the same artwork |
| `images/slide-1..3.svg` | Hero slider placeholders — replace with photographs |
| `images/photo-1..4.svg` | City band placeholders — replace with photographs |
| `netlify.toml` | Security headers and cache policy |
| `robots.txt` | Keeps the prototype out of search engines |

## Deploying

Connected to GitHub, so every push to `main` redeploys. To deploy by hand instead,
drop this folder onto https://app.netlify.com/drop.

## Motion

Three pieces of movement, all of them responses to something the visitor did:

- sections fade up as they are scrolled to, once each, never reversed
- the five city figures count up the first time they come into view
- the schemes row and the hero photographs are sliders the visitor drives,
  each with previous, next and position dots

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

## Photographs

The city photographs are real, and openly licensed. Each one was downloaded
from Wikimedia Commons under CC0 or CC BY-SA 4.0, re-encoded to the slot size,
and credited in the footer. Nothing is hot-linked, and nothing came from image
search, social media or another vendor's site.

| Slot | Showing | Licence |
|---|---|---|
| `slide-1.webp` | Corporation administrative building | CC BY-SA 4.0, Hemantghotkar1 |
| `slide-2.webp` | Jalgaon city by night | CC0, HongYu HenzaiSuru |
| `slide-3.webp` | District Collectorate | CC0, HongYu HenzaiSuru |
| `photo-1.webp` | Banana cultivation, Adgaon | CC0, Amol Pandharkar |
| `photo-2.webp` | Govt. Ayurvedic College and Hospital | CC BY-SA 4.0, HongYu HenzaiSuru |
| `photo-3.webp` | Jalgaon Junction railway station | CC BY-SA 4.0, Anup Sadi |
| `photo-4.webp` | Jalgaon Airport | CC BY-SA 4.0, Hemant Ghotkar |

`images/CREDITS.json` holds the full record, including the Commons page for
each file. **If a photograph is replaced, remove its line from the footer
credit.** The CC BY-SA ones require attribution; the CC0 ones do not, but are
credited anyway.

These are placeholders in the sense that matters: the final site should carry
the Corporation's own photographs, which is what the footer note says.

### Office bearers

All six portraits are in place, supplied by the Corporation's own website and
cropped to the card's 4:5 frame with the eyes on the upper third.

| File | Who |
|---|---|
| `bearer-1.jpg` | Chief Minister |
| `bearer-2.jpg` | Deputy Chief Minister |
| `bearer-3.jpg` | Deputy Chief Minister |
| `bearer-4.jpg` | Mayor |
| `bearer-5.jpg` | Deputy Mayor |
| `bearer-6.jpg` | Municipal Commissioner |

To replace one, drop in a new file at the same name — 320 × 400 or larger,
head-and-shoulders. To fall back to the monogram instead, remove `p:1` from
that person's line in the `BEARERS` list; the card restyles itself either way,
from a photograph frame to a compact circular monogram, so a partly-filled row
still looks deliberate.

`bearer-5.jpg` came from a 122 × 153 source and is upscaled, so it is softer
than the others. A better original would fix it.

## A note on page weight

About 680 KB over the wire — above the 500 KB ceiling in the tender. Roughly
210 KB is fonts and 450 KB is images.

Typography is Noto Serif Devanagari for headings and Noto Sans Devanagari for
everything else — one weight of the serif, two of the sans. **Nothing in the
stylesheet may ask for a weight the font link does not request**, or the browser
fakes it, and synthetic bold in Devanagari thickens strokes without respecting
conjuncts. That is why every rule uses 400 or 700 and none uses 800.

The production site closes both gaps, and the prototype deliberately does not:

- **Fonts self-hosted and subset** to the glyphs in use, taking 360 KB to under
  100 KB and stopping every visitor's IP address reaching Google.
- **Responsive images** — `srcset` serving a 400 px file to a phone instead of
  the single 800 px file this prototype serves to everyone. On the real site
  these are generated per upload by the image pipeline.

Neither is worth building into a static demo, but both are commitments in the
tender, so the number above should not be read as the production figure.

## Editing

Colours and fonts are CSS custom properties in the `:root` block at the top of
`index.html`, so a theme change is a few lines in one place. All Marathi and
English strings live in the `T` object in the script, one key per string.

## Officials' names and browser translation

Chrome offers to translate this page because it is marked `lang="mr"`, and its
machine translation turns दीपमाला काळे into "Deepma's black". Proper nouns are
therefore marked `translate="no"` — the Corporation's name in the masthead and
every office bearer's name and monogram. The rest of the page stays
translatable, which someone who reads neither Marathi nor English still needs.

**Add `translate="no"` to any new proper noun** — a ward name, an officer, a
scheme title with a person's name in it. Nothing else needs it.
