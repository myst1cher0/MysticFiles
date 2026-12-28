---
published: false
---

# Adding a news post

Create a new Markdown file in this folder for each update. Use a date-first filename so posts are easy to find, for example `_news/2026-12-28-site-launch.md`.

Add this front matter at the top of the file:

```yaml
---
layout: news
title: "A clear title for the update"
date: 2026-12-28
summary: "A short sentence shown on the news list."
---
```

Write the post below the closing `---` using Markdown:

```markdown
## What changed

Describe the update here. You can use headings, links, lists, and images.
```

Save and publish the file with the site. Jekyll automatically discovers every published document in `_news/`, creates a page at `/news/<filename>/`, and adds it to the News tab. Posts are listed newest first by their `date`.

Use a unique filename and a real publication date. The `summary` is optional; the `layout` should stay `news`. This README is for editing instructions and is excluded from the published news list.
