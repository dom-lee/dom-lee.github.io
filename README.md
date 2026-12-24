# Dongmyeong Lee — Personal Website

Static academic homepage built with plain HTML/CSS (no build step) for GitHub Pages.

## Local Preview

```bash
python3 -m http.server 8000
```

Open `http://localhost:8000`.

## Updating Media

Place your files under `assets/` (e.g., `profile.jpg`, `proprioground.mp4`, `bev-patch-pf.mp4`, `humanoid-soccer.mp4`) and replace the commented placeholder `<div>` blocks in `index.html` with `<img>` or `<video autoplay loop muted playsinline>` using `.portrait-media` / `.thumb-media`.

## Deploying to GitHub Pages (`dom-lee.github.io`)

1. Create a public GitHub repository named `dom-lee.github.io`.
2. Push this repository to `main`:
   ```bash
   git push -u origin main
   ```
3. In GitHub **Settings -> Pages**, set **Source** to *Deploy from a branch* (`main` / `/ (root)`).
   The site will be live at `https://dom-lee.github.io/`.
