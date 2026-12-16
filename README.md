# spinfunky

A static site. `index.html`, `memories.html`, and `styles.css` sit at the repo root. There is no build step. Upload the folder as-is.

SoundCloud links use `https://on.soundcloud.com/MDtv2RlRM3JhLRjkZb`, which opens the profile `https://soundcloud.com/spinfunky`. The mixes player embeds that profile.

`images/og.png` is the social share image (1200×630). The Open Graph image URL is already absolute (`https://spinfunky.github.io/images/og.png`) in `index.html`. Replace the file, then publish it, when you want a new share image.

## Hero photo

The hero (the area with the big "spinfunky" name) uses the club photo as its background. The files are `images/hero.jpg` (about 93 KB) and `images/hero.webp` (about 73 KB); browsers that support WebP get the smaller file.

To swap the photo:

1. Save the new image as `images/hero.jpg` and, if you can, also as `images/hero.webp`. Keep the same file names, or update both `background-image` lines under `.hero::before` in `styles.css`.
2. Adjust `background-position` under `.hero::before` (currently `18% 0%`, which keeps the disco balls at the top left in view on narrow screens).
3. If the text gets hard to read, darken the two gradient overlays under `.hero::after`.

The photo layer has a slight blur (`filter: blur(1.5px) ...`) to hide pixelation when a small source is stretched on wide screens.

## Memories page

`memories.html` is the photo page, linked as **Memories** in the top nav on both pages. It uses the same header, footer, and Mixes dropdown as the home page. On this page the dropdown uses the static list of mixes, because the SoundCloud player is only on the home page.

The photos are in `images/memories/`, numbered in the order they appear:

- `memory-N.jpg`: full view, long edge up to 1600px, shown in the lightbox.
- `memory-N-thumb.jpg`: thumbnail, long edge up to 800px, lazy-loaded in the grid.

EXIF data is stripped from all of them. The grid is a masonry layout (1 column on phones, 2 on tablets, 3 on desktop) that keeps each photo's shape. Clicking a photo opens it in a lightbox: Escape, the close button, or clicking the dark background closes it, and the arrow keys or arrow buttons move between photos. Without JavaScript, a photo opens as a plain image.

To add a photo, save it as the next `memory-N.jpg` and `memory-N-thumb.jpg`, then copy one `<li>` in the `.memories-grid` list and update the file names, `width`/`height`, and alt text.

## Mixes dropdown

The **Mixes** item in the top nav is a dropdown button. It lists direct links to each SoundCloud mix, newest first. Each link opens the track page on SoundCloud in a new tab. The panel scrolls when the list is long, and long titles are cut off with an ellipsis.

It opens on mouse hover and on keyboard focus, and toggles on click or tap. It closes on an outside click or tap, or on Escape. The small script for this is inline at the bottom of `index.html`, and the dropdown styles are at the end of `styles.css`.

### How the list stays current

- **Static list (works without JavaScript).** The mixes are hardcoded in the `<ul id="mixes-menu">` list in `index.html`.
- **Automatic refresh.** When the page loads, the script asks the embedded SoundCloud player for its tracks (Widget API `getSounds()`) and rebuilds the menu from them, sorted by upload date, newest first. A new upload therefore shows up in the menu without any edit. If the player or the API can't be reached, the static list stays.

To add a mix to the static list by hand, copy one `<li>` and put it at the top of the list:

```html
<li>
  <a href="https://soundcloud.com/spinfunky/your-track-slug" target="_blank" rel="noopener noreferrer">
    <span class="mix-title">Your mix title</span>
    <span class="sr-only">(opens in a new tab)</span>
  </a>
</li>
```

A subtle "Also on Mixcloud" link sits under the player in the Mixes section.

## Edit colors and type

Background, ink, muted text, and the single brass accent are the variables at the top of `styles.css` (`:root`). The wordmark is Space Grotesk and the interface is Inter, both loaded from Google Fonts in the page’s `<head>`.

## Deploy

Publish the repository root. Leave the build command empty. `.nojekyll` is included so GitHub Pages serves every file.

The user site is `https://spinfunky.github.io`, from the public repo `spinfunky/spinfunky.github.io`, branch `main`, folder `/` (root).

### GitHub Pages

Push to `main` on `spinfunky/spinfunky.github.io`. Pages for a `username.github.io` repository serves the root of `main`.

### Netlify

Drag this folder onto a manual deploy, or connect the repo with an empty build command and publish directory `.`.

### Cloudflare Pages

Framework preset None, empty build command, output directory `/`.
