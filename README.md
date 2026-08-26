# Supreme Choice Insurance Solutions — Site Audit Reports

Search, technical and copy review deliverables for **Supreme Choice Insurance Solutions** (Rancho Cucamonga, CA), built on the **GOAL Platform** brand system.

## Overview

This repository is a deliverables folder, not an application. Each page is a standalone, single-file HTML document designed for browser viewing and PDF export: inline CSS, inline SVG, base64 images, no build step, and no external dependency beyond the Inter webfont.

The current package audits `supreme-choice.com` after the August 21, 2026 rebuild — crawl, performance and markup data collected live on August 26, 2026; search volume and CPC from Google Keyword Planner plus clickstream (US, August 2026).

## Contents

| File | Description |
|------|-------------|
| `index.html` | Landing page / report hub — intro, one card per report, and the "first week, both lanes" priority list |
| `reports/1-SEO-Audit.html` | Search & technical audit — 11 sections: where the site stands, what the rebuild fixed, critical issues, site structure & demand, keyword targets, competitive position, technical checklist, titles & descriptions, action plan, what we need from you, method & sources |
| `reports/2-Copy-Review.html` | Copy review & rewrites — 6 sections: coverage accuracy, copy review, paste-ready rewrites, action plan, what we need from you, method & sources |

The two reports cross-link to each other and back to the hub.

## Deployment

The site is a zero-build static site deployed on **Vercel** from `main`:

- `index.html` serves at the root; reports are linked by relative path.
- `vercel.json` keeps `.html` URLs intact (no `cleanUrls` rewrites), so links must include the `.html` extension.
- `.vercelignore` excludes `README.md`, `CLAUDE.md`, and local tooling directories from the live site.

No build command, install step, or output directory is required — Vercel serves the repository root as static files.

## Working in this repo

See `CLAUDE.md` for the editing invariants — in particular that filenames stay hyphenated and space-free, and that every figure in the reports is hand-authored prose, not computed at runtime.
