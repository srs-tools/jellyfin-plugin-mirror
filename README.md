# Jellyfin plugin mirror

A fast copy of [IAmParadox27](https://github.com/IAmParadox27)'s Jellyfin plugin catalog
(Home Screen Sections, Media Bar, File Transformation, Plugin Pages, Custom Tabs, Collection Sections).

The original catalog (`https://www.iamparadox.dev/jellyfin/plugins/manifest.json`) can take 50–100 seconds
to answer Jellyfin, which makes the Dashboard's plugin catalog time out. This repository copies it every
6 hours with a GitHub Action, so Jellyfin can read it instantly.

**Repository URL for Jellyfin** (Dashboard → Plugins → Repositories):

```
https://raw.githubusercontent.com/srs-tools/jellyfin-plugin-mirror/main/manifest.json
```

- Only the catalog is copied. Plugin files still download from the author's own GitHub releases, and
  Jellyfin verifies each one against the checksum in the catalog.
- A copy is only saved when it is a valid catalog whose downloads all point at GitHub; otherwise the
  previous copy stays.
- All credit and support for the plugins goes to their author.
