# Website change log

## 2026-12-09 — Academic portfolio refresh

Baseline: `881ab130d805a064eee2a1f8f5562493910c1435`.

- Refined homepage and added research and project pages.
- Updated bibliography and online CV; removed PDF links pending a future release.
- Removed example pages and posts from publication, retaining their source for rollback.
- Replaced sample repository data and coauthor/venue entries.
- Updated metadata, accent colors, dark mode, and owl favicon.
- Retained the existing portrait and al-folio attribution.
- Disabled automatic CV PDF generation on push; manual rendering remains available.
- Updated the deployment workflow to use a supported Ruby 3.3 patch release after the previous version failed on the runner.

The refresh is isolated on the website-refresh branch for review. The original main branch is unchanged until merge. To reverse the refresh after merge, revert its merge commit rather than rewriting history.
