# Anna George — personal website

A plain HTML and CSS site, ready for GitHub Pages. No build step, no Jekyll, nothing to install.

## Files

- `index.html` holds all the words. Each section is marked with an `id` (about, research, projects, path, life, contact), so search for the section name and edit the text between the tags.
- `style.css` holds the look. The colours are the `--` variables at the top (`--sea`, `--coral`, `--sun` and so on).
- `.nojekyll` tells GitHub Pages to serve the files as they are.

## Common edits

- **Add a research project:** copy one `<article class="card taped proj">…</article>` block in the Research section and change its text. The pill colour is `pill` (teal), `pill y` (yellow) or `pill c` (coral).
- **Add your CV, GitHub or LinkedIn:** put `AnnaGeorge_CV.pdf` next to `index.html`, then un-comment the buttons in the Contact section and fill in your links.
- **Swap your headshot:** replace `anna.jpg` with another photo of the same name.
- **Add an underwater photo (after Florida):** save it next to `index.html` as `aqua-dive.jpg`, then in the AQUA2 card of the Research section delete the `<!--` and `-->` lines around the `<img class="shot" …>` line.

## Publishing on GitHub Pages

1. Sign in to GitHub and create a new **public** repository named `YOUR-USERNAME.github.io` (with your real username).
2. On the repository page choose **Add file → Upload files**, drag in `index.html`, `style.css` and `.nojekyll` (and any photo or CV), and commit.
3. Go to **Settings → Pages**, set **Source** to "Deploy from a branch", branch `main`, folder `/ (root)`, and save.
4. After a minute or two the site is live at `https://YOUR-USERNAME.github.io`.

To update it later, upload the changed files again in the same way, or edit them right on GitHub with the pencil icon.
