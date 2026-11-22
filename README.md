# Chaitanya Nalam's website

A Jekyll academic website using the AcademicPages / Minimal Mistakes theme from
[Siyue Liu's website](https://siyueliu112.github.io). The theme files are stored
locally; see [THEME.md](THEME.md) for source and license details.

## Edit content

- `_config.yml`: name, profile photo, contact links, and site settings.
- `_includes/biography.md`: biography shared by the home and About pages.
- `_data/publications.yml`: titles, authors, statuses, summaries, and links shared by the home and Publications pages.
- `_data/teaching.yml`: teaching assistance courses and semesters.
- `_data/service.yml` and `_data/workshops.yml`: external reviewing and workshops.
- `cv.html`: redirects the existing `/cv/` address to the downloadable PDF.
- `teaching.html`: courses and teaching terms.
- `service.html`: Service & Activities, with separate sections for external reviewing and workshops.
- `_includes/research-visit.html`: the dated research-visit highlight on Home and About.
- `assets/files/chaitanya-nalam-cv.pdf`: downloadable CV; replace it when updating the LaTeX CV.
- `_data/navigation.yml`: links across the top of the site.
- `images/Profile.jpg`: existing profile photo.
- `_sass/_custom.scss`: small site-specific style adjustments.

Clicking Email reveals the plain text from `author.email_display` in
`_config.yml`. This uses a native disclosure control and works without
JavaScript; it does not open an email application.

The existing `/about/` and `/publications/` URLs remain available, alongside
`/teaching/` and `/service/`. CV links open the PDF; `/cv/` redirects to it so
existing links still work. The homepage keeps the `#publications` and
`#teaching-assistance` anchors. Original travel
writing and legacy Jemdoc source files are retained.

## Preview locally

With Ruby and Bundler installed:

```sh
bundle config set --local path vendor/bundle
bundle install
bundle exec jekyll serve --host 127.0.0.1
```

Open <http://127.0.0.1:4000>. Restart the server after changing `_config.yml`.

To check the production build:

```sh
JEKYLL_ENV=production bundle exec jekyll build
```

Analytics uses the existing property and loads only in production, preserving
the site's Do Not Track setting. No remote theme or unsupported custom plugin
is required for GitHub Pages.

## Publication formatting

Use `group: manuscript`, `conference`, or `other` to place an entry on the
Publications page. The first three entries appear on the homepage. Keep submitted
manuscripts explicitly labeled with their submission status. Titles support inline
Markdown (for example `*k*`); summaries and author names are plain text.
