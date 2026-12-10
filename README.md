# spinfunky

A static site. `index.html`, `photos.html`, and `styles.css` sit at the repo root. There is no build step. Upload the folder as-is.

SoundCloud links use `https://on.soundcloud.com/MDtv2RlRM3JhLRjkZb`, which opens the profile `https://soundcloud.com/spinfunky`. The mixes player embeds that profile.

## Edit the tagline

In `index.html`, line 58, replace `Tagline TBD`:

```html
<p class="tagline">Tagline TBD</p>
```

The comment above that line is marked `EDIT tagline`.

## Edit the bio

In `index.html`, line 88, replace `TBD` inside `#bio-text`:

```html
<p id="bio-text" class="bio-text">TBD</p>
```

Add more `<p>` elements directly after it if the bio needs more than one paragraph. Leave the heading as `Bio`.

## Edit the photos

Photos live on `photos.html`, not the home page. There are six tiles, lines 61–122. Each one is a placeholder until you add a file.

For the first photo:

1. Save the image as `images/photo1.jpg`. If you use another extension, change it in the `src`.
2. Delete the `<div class="photo-placeholder">…</div>` for that tile.
3. On the surrounding `<figure>`, remove the class `is-placeholder` (leave `photo-tile`).
4. Uncomment the image and write a real alt description:

```html
<img src="images/photo1.jpg" alt="Describe this photo" width="900" height="1125">
```

Repeat for `images/photo2.jpg` (line 79) through `images/photo6.jpg` (line 119). A 4:5 portrait fits the tile; other shapes are cropped to fill.

`images/og.png` is the social share image (1200×630). It is not a gallery photo. The Open Graph image URL is already absolute (`https://spinfunky.github.io/images/og.png`) in `index.html` and `photos.html`. Replace the file, then publish it, when you want a new share image.

## Edit colors and type

Background, ink, muted text, and the single brass accent are the variables at the top of `styles.css` (`:root`). The wordmark is Space Grotesk and the interface is Inter, both loaded from Google Fonts in each page’s `<head>`.

## Deploy

Publish the repository root. Leave the build command empty. `.nojekyll` is included so GitHub Pages serves every file.

The user site is `https://spinfunky.github.io`, from the public repo `spinfunky/spinfunky.github.io`, branch `main`, folder `/` (root).

### GitHub Pages

Push to `main` on `spinfunky/spinfunky.github.io`. Pages for a `username.github.io` repository serves the root of `main`.

### Netlify

Drag this folder onto a manual deploy, or connect the repo with an empty build command and publish directory `.`.

### Cloudflare Pages

Framework preset None, empty build command, output directory `/`.
