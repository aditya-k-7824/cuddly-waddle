# Aditya Kshirsagar — personal CV website

A responsive, dependency-free static website. No npm packages, API keys, server, or internet connection are required.

## Open it

1. Extract the ZIP archive.
2. Open `index.html` in your browser.
3. To edit, open the folder in VS Code.

Optional local server (in WSL or a terminal opened in the folder):

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000. On Windows without WSL, use `py -m http.server 8000` if Python is installed.

## Files

- `index.html` — site structure, text, education and navigation.
- `styles.css` — responsive design, light/dark themes and print layout.
- `script.js` — theme switching, print action and active navigation.
- `README.md` — these instructions.

## Customize

Edit the education articles in `index.html` when you have college names, dates, grades and coursework to share. Add skills, projects, work experience, certifications and contact details below the education section; a comment marks the insertion point. No fictional experience or placeholder contact links are included. The monogram is inline SVG and can be replaced with your own photo later.

Colors are centralized at the top of `styles.css`. The site starts in dark mode; the theme button saves your preference when browser storage is available.

Use **Print CV / PDF** to open the browser print dialog and choose Save as PDF. The print layout removes navigation and decorative elements.

## Publish

Upload the three website files to a static web host (for example GitHub Pages). Keep them together in the same directory; `index.html` is the entry point. No build command is necessary.
