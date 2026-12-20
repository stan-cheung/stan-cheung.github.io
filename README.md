# stan-cheung.github.io

Personal academic website of Stan Cheung, built with [Jekyll](https://jekyllrb.com/) using the [Academic Pages](https://github.com/academicpages/academicpages.github.io) theme and deployed to GitHub Pages by `.github/workflows/jekyll.yml` on every push to `master`.

## Where things live

- `_pages/about.md`, `research.md`, `teaching.md`, `cv.md`: site pages. `cv.md` redirects to the CV PDF.
- `_data/navigation.yml`: top menu.
- `files/`: PDFs (CV and papers).
- `_config.yml`: site settings.

## Run locally

```
bundle install
bundle exec jekyll serve
```

Or use Docker Compose / the VS Code Dev Container.
