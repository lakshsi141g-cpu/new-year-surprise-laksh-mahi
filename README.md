# My Chuiya 🥺💗

A romantic, mobile-friendly New Year 2027 surprise from Laksh to Mahi. The site is a single self-contained `index.html`; no build step or npm dependencies are needed.

## Add your five photos

The five personal photos were not attached to this request, so add them before sharing the site:

1. Create an `images` folder in the repository.
2. Add the four gallery photos as `photo-1.jpg`, `photo-2.jpg`, `photo-3.jpg`, and `photo-4.jpg`.
3. Add the gift photo as `photo-5.jpg`.

The image elements use `object-fit: contain` so the full original image remains visible without cropping. If your originals use another file extension, update the matching `src="images/photo-N.jpg"` in `index.html` to match; do not just rename a PNG to `.jpg`.

## Publish on GitHub Pages

GitHub Actions deploys the repository root to Pages whenever you push to `main`. Enable **Settings → Pages → Build and deployment → Source: GitHub Actions** once for the repository. After the first successful deployment, the site is available at:

`https://lakshsi141g-cpu.github.io/new-year-surprise-laksh-mahi/`

You can also host the repository root as a static site on Netlify. No server or environment variables are required.

## What is included

- Eight navigable full-screen chapters with a progress indicator.
- Fireworks, browser-generated voice greeting, New Year countdown, music controls for the requested YouTube song, animated letter, photo gallery and gift reveal.
- Mouse/touch scratch card, animated rose, and a final Tom (Laksh) & Jerry (Mahi) page.

Music and voice start only after an interaction. Voice availability depends on the visitor's browser and device settings. The YouTube embed requires an internet connection and may be restricted in some regions.
