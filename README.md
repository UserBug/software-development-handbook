# Software Development Handbook

Practical approaches to the full software development lifecycle.

## Publish

Use the `main` branch and enable Settings > Pages > Deploy from a branch > main > / (root).

## Add an article

Create `en/articles/article-slug.md` and `uk/articles/article-slug.md` with matching `translation_id` values. Example front matter:

```yaml
---
title: Article title
lang: en
kind: article
translation_id: article-slug
description: A brief summary.
---
```

Then add a Markdown heading and article content. Use `lang: uk` and translated title and description in the Ukrainian file. The homepage lists articles automatically and the layout links matching translations. If a translation is missing, its language link goes to that language homepage.

Use shared assets under `assets/`. Links to local assets should use Jekyll's `relative_url` filter, e.g. `{{ '/assets/images/example.png' | relative_url }}`.

## License

Original articles and documentation are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit Stas Kochenkov (UserBug), link to the original material where reasonably practicable, link to the license, and indicate changes. See [LICENSE](LICENSE).
