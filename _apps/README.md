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
releases:
  - version: "1.0.0"
    date: "2026-12-29"
    notes: |
      - First public release.
      - Add changes and fixes here.
---
```

Write the app’s longer description below the closing `---` using Markdown. Keep `layout: app`. The `category`, `summary`, and `icon` fields are optional.

## Status

Set `status` to `Released`, `Coming soon`, or `Unavailable`. Status matching ignores capitalization, so `RELEASED`, `released`, and `Released` all use the same style:

- **Released** appears green.
- **Coming soon** appears amber.
- **Unavailable** appears red.

The Apps listing and the app’s detail page both use this status. A download link is enabled only when the status is Released and `download_url` contains a real public download URL. Otherwise the download button stays disabled.

## Release notes

Add releases to the `releases` list in the same app Markdown file. Each release has a version, date, and notes. Write notes as a YAML block (`|`) so you can use Markdown lists; releases are automatically shown newest-first on that app’s detail page:

```yaml
releases:
  - version: "1.1.0"
    date: "2026-12-30"
    notes: |
      - Added a new feature.
      - Fixed an issue.
  - version: "1.0.0"
    date: "2026-12-29"
    notes: |
      - First public release.
```

When the file is published with the site, Jekyll discovers it automatically, adds its card to `/apps/`, and creates a detail page at `/apps/<filename>/`. This README is for editing instructions and is excluded from the app listing.
