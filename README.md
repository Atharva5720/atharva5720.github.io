# atharva5720.github.io

Personal website built with [Quarto](https://quarto.org) and published on GitHub Pages from the `gh-pages` branch.

## Making changes

Run these in RStudio's Terminal, from this folder.

1. Edit the files (see the table below).
2. Preview: `quarto preview`. Check it in the browser, then press Ctrl+C.
3. Save to GitHub:

   ```bash
   git add .
   git commit -m "Short note on what changed"
   git push
   ```

4. Publish the live site: `quarto publish gh-pages`.
5. After 1–3 minutes, reload https://atharva5720.github.io with Ctrl+F5.

## Common changes

- **New CV:** overwrite `files/cv.pdf` with the same name, then steps 3–5.
- **Slide links:** put the PDF in `files/slides/`. In `talks.qmd`, `{.pill .off}` hides a link and `{.pill}` shows it.
- **Theme:** colours and fonts are in `custom-dark.scss` (Cyborg, the default) and `custom-light.scss` (Flatly).

## Files

| File | What it is |
|---|---|
| `_quarto.yml` | Site settings: navbar, theme, favicon, link previews, scripts |
| `index.qmd` | About page: bio, research interests, headshot and contact links |
| `research.qmd` | Delay project and next questions |
| `talks.qmd` | Publications, talks, team projects and writing, with link pills |
| `cv.qmd` | CV as a web page, with a PDF download button |
| `custom-dark.scss` / `custom-light.scss` | Violet accent, fonts and navbar colours |
| `styles.css` | Centred tabs, headshot card, link pills, table and heading styles |
| `toggle-icons.css` | Sun and moon icons on the dark/light switch |
| `pdf-newtab.html` | Opens PDF links in a new tab |
| `analytics.html` | GoatCounter visitor counts (code: `atharva5720`) |
| `files/` | Headshot, CV, slides, favicon and link preview image |
