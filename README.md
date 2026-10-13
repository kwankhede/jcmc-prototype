# Jalgaon City Municipal Corporation — design prototype

One page, one theme (forest green and brass). No build step, no dependencies.

| Path | What it is |
|---|---|
| `index.html` | The whole site — markup, styles and script in one file |
| `images/` | Photograph placeholders, to be replaced |
| `netlify.toml` | Security headers and cache policy |
| `robots.txt` | Keeps the prototype out of search engines |

## Deploying

**Drag and drop.** Go to https://app.netlify.com/drop and drop this folder or the
zip onto the page. A URL appears in seconds.

**From GitHub.** Push the folder, then in Netlify choose *Add new site → Import an
existing project*. Leave the build command empty and set the publish directory to `/`.

**CLI.** `npm i -g netlify-cli` then `netlify deploy --dir=. --prod`

## Replacing the photographs

Five placeholders sit in `images/`. Replace each file, keep the filename, and the
layout stays exactly as it is.

| File | Used for | Size to export | Keep under |
|---|---|---|---|
| `hero.svg` → `hero.webp` | Hero panel, beside the search | 880 × 550 (16:10) | 120 KB |
| `photo-1.svg` → `photo-1.webp` | Corporation building | 800 × 600 (4:3) | 70 KB |
| `photo-2.svg` → `photo-2.webp` | Civic amenities | 800 × 600 | 70 KB |
| `photo-3.svg` → `photo-3.webp` | Works in progress | 800 × 600 | 70 KB |
| `photo-4.svg` → `photo-4.webp` | Service centre | 800 × 600 | 70 KB |

After swapping the extension, update the five `src` attributes in `index.html`
(search for `images/`). Three rules worth keeping:

- **Export as WebP at about 75% quality.** A JPEG from a phone is 3–6 MB; the same
  picture as WebP at these dimensions is 40–80 KB and looks identical on screen.
- **Leave the `width` and `height` attributes alone.** They reserve the space before
  the image arrives, so nothing jumps while the page loads.
- **Write a real `alt` for the hero image.** The gallery images are decorative and
  carry `alt=""` deliberately, because their captions already say what they are.

The whole homepage must stay under 500 KB on first visit. Five images at the sizes
above come to roughly 400 KB, so that is the budget almost entirely spent — which is
why there are five slots and not fifteen.

## Two things to leave alone

`robots.txt` and the `noindex` tag. This closely resembles a real government site and
must not appear in search results or be mistaken for the live `jcmc.gov.in`.

The **संकल्पचित्र नमुना · Prototype** badge in the footer — the only thing on the page
telling a reader this is not the live site.

## Editing

Colours and fonts are CSS custom properties in the `:root` block at the top of
`index.html`. Content lives in the JavaScript arrays near the bottom — services,
notices, departments, office bearers — each as a Marathi/English pair.
