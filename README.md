# spinfunky

A one-page DJ site. Plain `index.html` and `styles.css` at the repo root — no build step, no framework. Upload the folder as-is to any static host.

The SoundCloud buttons use the short link `https://on.soundcloud.com/MDtv2RlRM3JhLRjkZb`, which redirects to the profile `https://soundcloud.com/spinfunky`. The mixes section embeds that profile with the official SoundCloud player.

## Edit the tagline

In `index.html`, replace the text on the tagline line (currently `Tagline TBD`):

```html
<p class="tagline">Tagline TBD</p>
```

That paragraph is line 59, directly under the `spinfunky` heading. The HTML comment above it is marked `EDIT tagline`.

## Edit the bio

In `index.html`, replace `TBD` inside the paragraph with id `bio-text` (line 105):

```html
<p id="bio-text">TBD</p>
```

Add more `<p>` elements inside `<div class="bio-panel">` if the bio needs multiple paragraphs. Leave the heading text as `Bio`.

## Edit the photos

The Photos section is three tiles in `index.html` (lines 115–152). Each tile is a placeholder until you add a file.

For the first photo:

1. Save the image as `images/photo1.jpg`. PNG works too — if you use another extension, change it in the `src` below.
2. Delete the placeholder `<div class="photo-placeholder">…</div>` for that tile.
3. On the surrounding `<figure>`, remove the class `is-placeholder` (leave `photo-tile`).
4. Uncomment the image line and replace the alt text with a real description:

```html
<img src="images/photo1.jpg" alt="Describe this photo" width="900" height="1125">
```

Do the same for `images/photo2.jpg` (line 135) and `images/photo3.jpg` (line 147). Portrait photos around a 4:5 ratio fit the tiles; anything else is cropped to fill (`object-fit: cover`).

`images/og.png` is the social share image (1200×630). It is not one of the photo tiles. After the site has a public URL, change the `og:image` and `twitter:image` meta tags near the top of `index.html` (lines 17 and 23) from `images/og.png` to the absolute URL, for example `https://your-domain.com/images/og.png`. Facebook, Slack, and iMessage ignore relative image paths. Add your live site URL as `og:url` in that same block.

## Edit colors

Accent colors, background, and fonts are the variables at the top of `styles.css` (`:root`, lines 3–17). The display face is Bricolage Grotesque and the body face is Outfit, both loaded from Google Fonts in the `<head>` of `index.html`.

## Deploy

Publish the repository root. Do not set a build command. `index.html` is already in the root, and `.nojekyll` is included so GitHub Pages serves the folder as static files.

### GitHub Pages

1. Push this folder to a GitHub repository.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select the branch you pushed (for example `main`) and the folder **`/ (root)`**.
5. Save. The site is published at `https://<user>.github.io/<repo>/` (or `https://<user>.github.io/` if the repo is named `<user>.github.io`).

### Netlify

1. Go to [app.netlify.com](https://app.netlify.com) → **Add new site**.
2. Either drag this folder onto **Deploy manually**, or connect the Git repository.
3. If Netlify asks for build settings: leave **Build command** empty and set **Publish directory** to `.` (the repo root).

### Cloudflare Pages

1. In the Cloudflare dashboard open **Workers & Pages → Create → Pages → Connect to Git** (or direct upload).
2. Framework preset: **None**.
3. Leave **Build command** empty.
4. Set **Build output directory** to `/` (the repository root).

Any other static host (including Vercel) works the same way: no install, no build, output is this folder.
