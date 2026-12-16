# Agent instructions

## Publish

Use the `main` branch and enable Settings > Pages > Deploy from a branch > main > / (root).

## Add an article

Create `en/articles/article-slug.md` and `uk/articles/article-slug.md` with the article heading as their first line. Do not put YAML front matter in articles: GitHub renders it as a metadata table.

Language, article type, and layout are configured by directory in `_config.yml`. Add path-specific defaults there for each translation's title, description, and matching `translation_id`. The homepage lists articles automatically and the layout links matching translations. If a translation is missing, its language link goes to that language homepage. GitHub Pages processes Markdown without front matter using its built-in optional-front-matter plugin.

Use shared assets under `assets/`. Links to local assets should use Jekyll's `relative_url` filter, e.g. `{{ '/assets/images/example.png' | relative_url }}`.

## Article cover images

For an optional cover illustration, store the shared image under `assets/images/` and set `cover_image`, localized `cover_alt`, `cover_width`, and `cover_height` in the path-specific defaults for each translation. The layout renders it above the heading, flush with the header and the full centered column, without duplicating the image in Markdown. Keep the reading column at a maximum of 52rem and preserve responsive behavior on mobile.
