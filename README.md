# Supreme Choice Insurance Solutions — SEO Keyword Reports

Organic search keyword research and content strategy for **Supreme Choice Insurance Solutions** (Rancho Cucamonga, CA), built on the **GOAL Platform** brand system.

## Overview

This repository contains a standalone, single-file HTML report designed for browser viewing and PDF export. The report uses inline CSS and inline SVG with no build step and no external dependencies beyond the Inter webfont.

The research covers non-standard auto and home coverage: 60 target keywords across 10 content clusters, 73,450 combined US monthly searches, $13.94 average CPC. Volume and CPC come from Google Keyword Planner via Keywords Everywhere (US national, pulled July 19, 2026).

## Contents

The current package (July 19, 2026):

| File | Description |
|------|-------------|
| `index.html` | Landing page / report hub — sidebar nav linking to the report |
| `Supreme-Choice-SEO-Keyword-Report-7-19-26.html` | SEO keyword report — key metrics, cluster and intent mix, top opportunities by volume and CPC, phased publishing plan, and the full 60-keyword set |
| `Supreme-Choice-SEO-Keyword-Strategy-7-19-26.md` | Companion table — page title and meta description for each of the 60 keywords |

The HTML report and the markdown table are complementary views of one dataset: the report carries volume and CPC, the table carries the titles and descriptions. Neither is a superset of the other.

## Deployment

The site is a zero-build static site, ready to deploy on **Vercel**:

- `index.html` serves at the root; the report is linked by relative path.
- `vercel.json` keeps `.html` URLs intact (no `cleanUrls` rewrites), so links must include the `.html` extension.
- `.vercelignore` excludes `README.md`, `CLAUDE.md`, and local tooling directories from the live site.

No build command, install step, or output directory is required — Vercel serves the repository root as static files.

## Working in this repo

See `CLAUDE.md` for the editing invariants, in particular the fact that every aggregate in the report HTML (volume totals, intent counts, donut geometry, bar widths) is hand-authored and must be kept in sync by hand.
