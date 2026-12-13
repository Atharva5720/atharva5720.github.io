# Personal website (Quarto + GitHub Pages)

## One-time setup

1. Install [Quarto](https://quarto.org/docs/get-started/) and [Git](https://git-scm.com/downloads). RStudio already supports Quarto.
2. Unzip this folder. In RStudio: File → New Project → Existing Directory → choose this folder.
3. In `_quarto.yml`, replace both `YOUR-GITHUB-USERNAME` placeholders with your GitHub username.
4. Put a public copy of your CV at `files/cv.pdf`. Leave your phone number out of this copy.
5. Preview locally: in RStudio's **Terminal** tab, run `quarto preview`. Edits refresh in the browser.

## Publish

6. On GitHub, create a new **public, empty** repository named exactly `YOUR-GITHUB-USERNAME.github.io`. Don't add a README.
7. In the Terminal, from this folder:

   ```bash
   git init
   git add .
   git commit -m "First version of website"
   git branch -M main
   git remote add origin https://github.com/YOUR-GITHUB-USERNAME/YOUR-GITHUB-USERNAME.github.io.git
   git push -u origin main
   quarto publish gh-pages
   ```

   Answer `Y` when asked. Quarto renders the site and pushes it to a `gh-pages` branch.
8. On GitHub: repository → Settings → Pages → Source: **Deploy from a branch**, branch `gh-pages`, folder `/ (root)`. Save.
9. After a minute or two, the site is live at `https://YOUR-GITHUB-USERNAME.github.io`.

## Updating later

Edit the `.qmd` files, then:

```bash
git add . && git commit -m "Update" && git push
quarto publish gh-pages
```

## Files

| File | What it is |
|---|---|
| `_quarto.yml` | Site title, navigation bar, links, theme |
| `index.qmd` | About page: headshot, profile links, bio and research interests |
| `research.qmd` | Delay project and future directions |
| `talks.qmd` | Publications, talks, team projects and writing, with link pills |
| `cv.qmd` | CV as a web page, with a PDF download link |
| `custom-dark.scss` / `custom-light.scss` | Violet accent, fonts and navbar colours for Cyborg (default) and Flatly |
| `styles.css` | Centred tabs, softer underlines, link pills |
| `files/` | `headshot.png` (placeholder, replace) and `cv.pdf` (add) |

## Placeholders to fill

- `YOUR-GITHUB-USERNAME`, `YOUR-ORCID-ID`, `YOUR-SCHOLAR-ID` in `_quarto.yml` and `index.qmd`. Delete a link you don't have.
- `files/headshot.png`: replace with a square photo, keeping the name or updating `image:` in `index.qmd`.
- `TODO` links in `talks.qmd`: replace with real URLs, or delete that pill.
