# Wonseong Kim — academic homepage

A single-page academic homepage for GitHub Pages. Plain HTML with inline CSS, no build step.

- `index.html` — the page (About, Research, CV)
- `assets/wonseong-kim.jpg` — profile photo
- `assets/wonseong-kim-cv.pdf` — full CV (December 2026)

## Publish on GitHub Pages

1. **Settings → Pages → Deploy from a branch**, branch `main`, folder `/ (root)`.
2. The site is served at `https://<username>.github.io/profilepage/`.
   For `https://<username>.github.io/`, put these files in a repository named `<username>.github.io`.

GitHub Pages on a private repository needs a paid plan; otherwise make the repository public.

## Preview locally

```
python -m http.server 8000
```
