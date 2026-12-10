# spinfunky

A static site. `index.html` and `styles.css` sit at the repo root. There is no build step. Upload the folder as-is.

SoundCloud links use `https://on.soundcloud.com/MDtv2RlRM3JhLRjkZb`, which opens the profile `https://soundcloud.com/spinfunky`. The mixes player embeds that profile.

`images/og.png` is the social share image (1200×630). The Open Graph image URL is already absolute (`https://spinfunky.github.io/images/og.png`) in `index.html`. Replace the file, then publish it, when you want a new share image.

## Mixes dropdown

The **Mixes** item in the top nav is a dropdown button with two links, both opening in a new tab:

- SoundCloud: `https://on.soundcloud.com/MDtv2RlRM3JhLRjkZb`
- Mixcloud: `https://www.mixcloud.com/spinfunky/`

It opens on mouse hover and on keyboard focus, and toggles on click or tap. It closes on an outside click or tap, or on Escape. The small script for this is inline at the bottom of `index.html`, and the dropdown styles are at the end of `styles.css`. A subtle "Also on Mixcloud" link sits under the player in the Mixes section.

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
