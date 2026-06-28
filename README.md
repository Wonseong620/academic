# Academic Portfolio

A responsive, accessible academic portfolio designed for GitHub Pages. It is plain HTML, CSS, and JavaScript, so no build process is required.

## Personalize

Open `index.html` and replace:

- `Alex Morgan`, `AM`, and the example university
- Email address, location, biography, metrics, research, publications, and courses
- Placeholder `#` publication/news links
- Google Scholar, GitHub, and LinkedIn profile URLs
- `assets/alex-morgan-cv.txt` with your real PDF, then update the CV link

## Publish on GitHub Pages

1. Create a GitHub repository, such as `yourusername.github.io`.
2. Upload the contents of this folder to the repository root.
3. In **Settings → Pages**, choose **Deploy from a branch**.
4. Select the `main` branch and `/ (root)`, then save.

For a project repository, the same steps work at `yourusername.github.io/repository-name/`.

## Preview locally

Run a local server in this folder:

```powershell
python -m http.server 8000
```

Then open `http://localhost:8000`.
