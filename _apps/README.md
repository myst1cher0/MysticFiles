---
published: false
---

# Adding an app

Create one Markdown file per app in this folder. Use a short, unique filename such as `_apps/my-new-app.md`.

Add front matter at the top:

```yaml
---
layout: app
title: "My New App"
category: "Android · Utility"
summary: "A short description shown on the Apps page."
status: "Coming soon"
icon: "fas fa-mobile-alt"
# download_url: "https://example.com/my-app.apk"
---
```

Write the app’s longer description below the closing `---` using Markdown. Keep `layout: app`. The `category`, `summary`, `status`, and `icon` fields are optional; `download_url` is optional and should only be added when you have a real public download. Without a download URL, the Download button stays disabled.

When the file is published with the site, Jekyll discovers it automatically, adds its card to `/apps/`, and creates a detail page at `/apps/<filename>/`. This README is for editing instructions and is excluded from the app listing.
