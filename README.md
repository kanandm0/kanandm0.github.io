# kanandm0.github.io

Source for my analytics portfolio, built with [Quarto](https://quarto.org) and published to GitHub Pages.

## Run locally

```bash
quarto preview
```

## Add a weekly project

1. Copy `_templates/case-study.qmd` to `projects/<project-name>/index.qmd` and put its images in `projects/<project-name>/images/`.
2. Fill in the front matter (title, description, date, image, categories) and the sections.
3. To publish a notebook instead, drop the `.ipynb` into the project folder and add the same front matter in its first raw cell.
4. Commit and push to `main`. The **Publish site** action renders the site and deploys it to the `gh-pages` branch.

## One-time GitHub setup

After the first push, the action creates the `gh-pages` branch. Then go to **Settings → Pages** and set the source to **Deploy from a branch**, branch `gh-pages`, folder `/ (root)`.
