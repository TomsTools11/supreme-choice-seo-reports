# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A deliverables folder for client-facing audit reports, not an application. There is **no build, no test suite, no package manager, and no linter** — nothing to run. Work here means editing content files directly; the site is served as static files straight from the repo root.

Client: Supreme Choice Insurance Solutions (contact: John Hunt), Rancho Cucamonga, CA. Reports are produced under GOAL Performance Marketing branding.

Filenames are hyphenated and URL-safe because they are served directly as paths — **never introduce spaces into a filename here**, and update every link if a file is renamed.

## Deployment

Static site on Vercel, deployed from GitHub (`TomsTools11/supreme-choice-seo-reports`) — a push to `main` is the deploy. There is no build command, install step, or output directory; Vercel serves the repo root.

`vercel.json` sets `cleanUrls: false`, so **every internal link must keep its `.html` extension**. Dropping the extension 404s. `.vercelignore` keeps `README.md`, `CLAUDE.md`, and local tooling dirs off the live site.

## Structure

```
index.html                      report hub
reports/1-SEO-Audit.html        search & technical audit  (11 sections, #s1–#s11)
reports/2-Copy-Review.html      copy review & rewrites    (6 sections, #s1–#s6)
```

- `index.html` is the hub: navy header bar, an intro, one card per report, and a "first week, both lanes" priority list. Adding a report means adding a card here.
- Each report links back with `href="../index.html"` and sideways to its sibling by bare filename (`1-SEO-Audit.html` / `2-Copy-Review.html`). Keep those three link paths intact when moving files.
- Each report has a fixed 288px navy sidebar whose `<nav>` anchors to `#s1…#sN` on the main column. Adding or renumbering a section means updating both the nav and the section `id`.

## Editing the reports

Every report is a single self-contained HTML file: inline `<style>`, inline SVG, base64-encoded screenshots, and an inline `<script>`; the only external request is the Google Fonts Inter webfont. Open one directly in a browser — a `@media print` block renders it to PDF.

**Every figure in these pages is hand-authored, not computed at runtime.** Counts, totals, percentages and chart geometry are typed into the markup, and the same number often appears in several places — a card, a section heading, a table subtotal, the hub page's card blurb. Changing a data point means finding and updating each occurrence by hand, then checking the arithmetic; nothing errors when a number goes stale, the page just states something untrue.

Where charts are driven by `data-*` attributes read by an `IntersectionObserver` on scroll, those attributes are percentages of a stated scale, not raw counts, and must be recalculated when the underlying values change. A stale attribute does not error — it silently draws the wrong chart.

Both reports date-stamp their data in the method & sources section (currently August 26, 2026). Re-running the audit means updating those stamps along with the figures.

## Style

Colors are CSS custom properties on `:root` (`--blue`, `--navy`, `--mint`, `--ink`, `--body`, `--muted`, `--success`, `--warning`, `--error`, …). Use them rather than hardcoding hex values, except in chart segments where per-series fills are already inline. The two reports and the hub share the same token set — port a change across all three so the pages stay identical.
