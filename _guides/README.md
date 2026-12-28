---
published: false
---

# Adding a guide

Create one Markdown file per guide in this folder. Use a short, descriptive filename such as `_guides/installing-my-app.md`.

Start the file with front matter:

```yaml
---
layout: guide
title: "A clear title for the guide"
date: 2026-12-28
summary: "A short description shown on the Guides page."
---
```

Write the guide below the closing `---` in Markdown:

```markdown
## Before you begin

Add your instructions here. Markdown supports headings, lists, links, images, and code blocks.
```

Save and publish the file with the site. Jekyll discovers published documents in `_guides/`, creates an individual page at `/guides/<filename>/`, and automatically lists it on the Guides page. Entries are sorted newest first by `date`.

Use a unique filename and include the date the guide was published so the newest guides sort correctly. The `summary` is optional; keep `layout: guide`. This README is for your editing instructions and is excluded from the published guide list.
