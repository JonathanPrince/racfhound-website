# racfhound-website

GitHub Pages site for [RACFHound](https://github.com/JonathanPrince/racfhound).

Built with Jekyll. GitHub Pages builds it automatically on push — no CI workflow needed.

## Local development

```bash
bundle install
bundle exec jekyll serve --livereload
```

Then open http://localhost:4000.

## Deploy

Push to the `main` branch. In your repository settings, set **Pages → Source** to `Deploy from a branch` → `main` / `/ (root)`. GitHub builds and publishes automatically.

## Structure

```
_config.yml         Site config (title, nav, URL)
_layouts/           Base layouts (default, page)
_includes/          Partials (header, footer)
assets/css/         Stylesheet
index.md            Home page
docs/               Documentation pages
404.html            Custom 404
```
