# christensen.xyz

Static [Jekyll](https://jekyllrb.com/) website configured for [GitHub Pages](https://pages.github.com/) with the custom domain `christensen.xyz`.

## Structure

* `_config.yml` — Site configuration, permalink format, Kramdown/SCSS settings, and Jekyll plugins (`jekyll-feed`, `jekyll-sitemap`).
* `CNAME` — Custom domain declaration (`christensen.xyz`) for GitHub Pages.
* `_layouts/` & `_includes/` — Base HTML5 templates and shared header/footer/head partials.
* `_sass/` & `assets/css/style.scss` — Minimal responsive stylesheet with automatic light/dark mode support.
* `_posts/` — Add Markdown blog posts as `YYYY-MM-DD-slug.md`.
* `.github/workflows/pages.yml` — GitHub Actions workflow that builds with Jekyll 4, checks internal links, and deploys to GitHub Pages on pushes to `main`.

## Local development

```bash
bundle install
bundle exec jekyll serve
```

## Custom domain DNS

To point `christensen.xyz` to GitHub Pages, configure the following DNS records at your DNS provider and then enable **Enforce HTTPS** in **Settings → Pages**:

* Apex (`@`) `A` records:
  * `185.199.108.153`
  * `185.199.109.153`
  * `185.199.110.153`
  * `185.199.111.153`
* Optional apex (`@`) `AAAA` records:
  * `2606:50c0:8000::153`
  * `2606:50c0:8001::153`
  * `2606:50c0:8002::153`
  * `2606:50c0:8003::153`
* Optional `www` `CNAME` record pointing to `derekdac.github.io`.
