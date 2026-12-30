# Personal academic website

A Quarto site: you edit `.qmd` files (markdown), Quarto renders them into a
static site in `docs/`, and GitHub Pages serves that folder.

## One-time setup

1. **Install Quarto** from <https://quarto.org/docs/get-started/>. If you use
   RStudio, a recent version already bundles it.

2. **Fill in the placeholders.** Everything in `[square brackets]` is a slot to
   fill or delete. Start with `_quarto.yml` — your name, GitHub username, and
   email appear in the navbar and site metadata.

3. **Add your files** to `files/`:
   - `photo.jpg` — a headshot, roughly square, 600px or larger
   - `cv.pdf` — your CV
   - `favicon.png` — optional, 32×32

4. **Preview locally.** From this folder:

   ```
   quarto preview
   ```

   That opens the site in a browser and live-reloads as you save.

## Publishing to GitHub Pages

1. Create a repo. Name it `yourusername.github.io` to get a root-level URL, or
   anything else to get `yourusername.github.io/reponame`.

2. Render and push:

   ```
   quarto render
   git init
   git add .
   git commit -m "Initial site"
   git branch -M main
   git remote add origin https://github.com/yourusername/YOURREPO.git
   git push -u origin main
   ```

3. In the repo, go to **Settings → Pages**. Set Source to **Deploy from a
   branch**, branch `main`, folder **`/docs`**. Save.

4. Wait a minute, then visit the URL shown in that settings panel.

From then on the loop is: edit a `.qmd`, run `quarto render`, commit, push. The
site updates within a minute or so.

> If you'd rather not commit the rendered output, `quarto publish gh-pages`
> handles the build and pushes it to a separate `gh-pages` branch instead. Either
> works; committing `docs/` is easier to reason about when something breaks.

## Custom domain

Buy a domain, add it under Settings → Pages → Custom domain, and create a CNAME
record at your registrar pointing to `yourusername.github.io`. Quarto needs a
`CNAME` file preserved in `docs/`; add it to a `_quarto.yml` `resources:` entry
so a re-render doesn't delete it.

## Files

```
_quarto.yml     site config: navbar, tabs, theme, fonts
styles.css      custom palette and typography
index.qmd       About / landing page
research.qmd    publications, working papers, data & code
teaching.qmd    courses, mentoring, prepared to teach
cv.qmd          CV summary + PDF download
files/          photo, CV pdf, favicon
docs/           generated output — do not edit by hand
```
