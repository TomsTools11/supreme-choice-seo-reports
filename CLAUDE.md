# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A deliverables folder for client-facing SEO keyword reports, not an application. There is **no build, no test suite, no package manager, no linter, and no git repo** — nothing to run. Work here means editing two content files directly.

Client: Supreme Choice Insurance Solutions (contact: John Hunt), Rancho Cucamonga, CA. Reports are produced under GOAL Performance Marketing branding.

Files are dated `M-D-YY` (`7-19-26` = July 19, 2026) and accumulate as pairs, one pair per research run. Filenames contain spaces — quote them in shell commands.

## The paired-file model

The two files are **complementary views of one 60-keyword dataset, and neither is a superset of the other**. You cannot regenerate one from the other:

| File | Holds | Lacks |
|---|---|---|
| `Supreme Choice SEO Keyword Strategy 7-19-26.md` | one row per keyword: cluster, keyword, search intent, page title (50–60 chars), meta description (140–160 chars) | search volume, CPC |
| `Supreme Choice SEO Keyword Report 7-19-26.html` | volume, CPC, cluster subtotals, charts, recommendations | titles, descriptions |

The HTML calls the `.md` "the companion table" and depends on it for the title/description deliverable. Edit them together.

The dataset shape is 10 clusters × 6 keywords = 60. Volume and CPC come from Google Keyword Planner via Keywords Everywhere, US national — city-level terms (`... rancho cucamonga`) mostly report no volume and render as `&mdash;`.

## Editing the HTML report: derived values are hand-encoded

The report is a single self-contained HTML file (inline `<style>`, inline SVG logo, one inline `<script>`; the only external request is the Google Fonts Inter webfont). Open it directly in a browser — a `@media print` block renders it to PDF.

**Every aggregate in it is hand-authored, not computed at runtime.** Changing any keyword, volume, or intent value means updating all of these by hand:

- **Volume totals reconcile three ways to the same number** (currently 73,450): the exec-summary figure and KPI card, the section 02 cluster table (`<span class="big">`), and the section 05 per-cluster badges (`.kwt`) plus per-keyword values (`.kv`). All three sums must match.
- **Intent counts** in the section 02 donut legend must sum to 60 and match the `.md`'s Search Intent column (currently commercial 30, informational 12, local 10, transactional 7, navigational 1).
- **Donut geometry**: each `.seg` circle carries `data-dash` (percent of 60) and `data-offset` (cumulative percent of preceding segments). These are percentages, not counts, and must be recalculated when the intent mix changes.
- **Bar widths**: each section 03 `<i data-w="...">` is a percentage of a 4,400-search cap stated in the section subhead. `insurance agent near me` (49,500/mo) is deliberately excluded from this scale and called out in the `.fnote` instead.
- **"N of 60" / "N/6" counts**: the KPI cards and the section 02 *Measured* column count terms with reported data. Note that volume-measured and CPC-measured counts differ and are tracked separately.

The `IntersectionObserver` at the bottom animates bars and donut segments by reading those `data-*` attributes on scroll. A stale attribute does not error — it silently draws the wrong chart. Verify totals arithmetically after editing rather than trusting the rendered page.

## Report structure

Fixed 288px navy sidebar + main column. Exec summary, then five numbered sections: `#s1` Key metrics → `#s2` Clusters and intent → `#s3` Top opportunities → `#s4` Recommendations → `#s5` Full keyword set. The sidebar `<nav>` anchors to these IDs; adding or renumbering a section means updating both.

Colors are CSS custom properties on `:root` (`--blue`, `--navy`, `--mint`, etc.). Use them rather than hardcoding hex values, except in the chart segments where per-series fills are already inline.
