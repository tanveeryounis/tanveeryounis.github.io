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

The refresh was merged into main in `dd8537894ad5b0edd414ffd398cf6e2e971e7270`. Revert the relevant commit to roll back without rewriting history.

## 2026-12-09 — Restore original visual theme

- Restored the original al-folio accent colors from the pre-refresh version.
- Disabled dark mode so the site uses its original light theme consistently.
- Preserved the revised website content and online CV.

## 2026-12-09 — Publication metadata verification

- Verified and added DOI links and full author names for the 2023 ICAI paper and 2019 Springer chapter.
- Updated the online CV to match the corrected bibliography.
- Preserved existing publication order and excluded non-public manuscripts.

## 2026-12-09 — Restore original favicon

- Restored the original al-folio atom favicon. The remaining visual and content settings are unchanged.

## 2026-12-09 — Publication previews

- Linked the uploaded E3D-NVS and EGSplat animations and survey figure to their bibliography entries.
- Retained the existing SplatFusion preview and publication ordering.

## 2026-12-09 — Homepage research positioning

Baseline: `d43545bd58a151d270776733f33829b8b4e7b258`.

- Fixed the site title so the full name appears in the homepage heading and page metadata.
- Refined the biography and research interests; distinguished established research expertise from future application interests.
- Added anticipated doctoral completion and research opportunity availability.
- Retained the online CV link, portrait, existing publication previews, light theme, original accent colors, and atom favicon.
- Reduced homepage social icon sizes and standardized section headings.

## 2026-12-09 — Future research interests

- Added robotic perception and world models to the homepage's forward-looking research interests and applications.

## 2026-12-09 — Research, projects, publications and online CV

Baseline: `dda70ae5af4c65f192ddd6ee6abe7e3f930e713b`.

- Organized the Research page around three established scientific themes and future directions, including robotic perception and world models.
- Matched the visual presentation of all three research projects using the uploaded result animations.
- Improved publication link labels, author visibility and year-heading readability; retained chronological grouping and the six public entries.
- Synchronized the online CV with the public academic record, including expected completion, research and teaching experience, distinctions, service and technical skills.
- Preserved the original theme, favicon, homepage, and online-only CV; did not add nonpublic manuscripts or claim source code availability.

## 2026-12-09 — Online CV print view

Baseline: `b26e4661803a0bd0bb71dfb5ad124f8cce271d0b`.

- Added a Print / Save PDF button using the browser's native print dialog.
- Added CV-only A4 print styles that hide navigation, sidebar, footer and print controls, expand the central content, and preserve the existing CV typography and card structure.
- Kept the screen layout and CV data unchanged; no PDF file is generated or attached by the site.

## 2026-12-09 — CV print heading

- Hidden the page title and introductory description in the printed CV only. The online header remains unchanged.

## 2026-12-09 — Additional publication thumbnails

- Linked the uploaded PNG previews for the ICAI 2023 paper and Springer 2019 chapter.
