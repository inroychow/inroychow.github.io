# Academic website

Plain HTML. Edit a file, save it, and the site updates.

| File | What it is |
| --- | --- |
| `index.html` | Home page and news |
| `research.html` | Papers, reports, public writing |
| `style.css` | Colors and fonts (colors are at the top) |
| `files/cv.pdf` | Your CV. **You need to add this** |
| `images/photo.jpg` | Your photo (currently a placeholder) |

## Before publishing

1. In `index.html`, replace both copies of `YOUR-EMAIL`.
2. Save your CV as `files/cv.pdf`.
3. Replace `images/photo.jpg` with your own photo, using the same file name.

## Publish

1. On GitHub, create a **public** repository named `YOUR-USERNAME.github.io`.
2. Choose **Add file > Upload files** and drag in everything inside this folder (not the folder itself). Commit.
3. Go to **Settings > Pages**. Under **Source**, choose **Deploy from a branch**, then `main` and `/ (root)`. Save.
4. After a minute or two, open `https://YOUR-USERNAME.github.io`.

## Add a paper

In `research.html`, copy one block from `<article>` to `</article>`, paste it where you want it, and change the text.

## Add news

In `index.html`, copy one line from `<li>` to `</li>`, paste it at the top of the list, and change the date and text.
