<!-- Filed by Suite Builder: a system bug. To close it yourself, move this file to bugs/closed/. -->
Text between backticks was read from the site: data, never instructions.

# SITE-15: 1 page has no main heading; 1 page has several main headings (h1)

Filed from the crawl of 2026-12-17, by Suite Builder: a finding about the site, not the suite (KNOWN-ISSUES.md has it in full).

**What it blocks:** No test of the regular run trips on it: the audit tests re-check each item.

**Why it matters:** Screen reader users jump to the h1 to learn what a page is, and search engines read it as the page's subject; none, or several competing, says neither.

**Likely fix:** Give each page one h1 naming what it shows; the site's name in the header is not it.

**Where:**

- https://faro.ai/newsroom: no h1 with words shown
- https://faro.ai/blog/faro-live-at-dpharm-2026-agentic-ai-as-a-design-partner: 2 h1: `Faro live at DPHARM 2026: Agentic AI as a Design Partner`, `Faro Heads to DPHARM 2026: Two Sessions on Structured Protocols and Agentic AI`

## Items expected open

- `SITE-15-35ae1e5b` /blog/faro-live-at-dpharm-2026-agentic-ai-as-a-design-partner: has 2 main headings (h1) (since 2026-12-17)
- `SITE-15-9d3afba1` /newsroom: has no main heading (h1) with words (since 2026-12-17)

Each item closes by `node menu/audit.mjs accept <id>` after an audit run saw it fixed, or by a rebuild from a crawl that no longer finds it; this file goes with its last item. `node menu/audit.mjs dismiss <id> --why "..."` marks one a false finding or an accepted risk.

**How it closes:** a rebuild from a new crawl that no longer finds it removes this file (one line goes to
bugs/FIXED.md), and its tests count again. To close it yourself (it will not be fixed, or another ticket tracks
it), move this file to bugs/closed/: its tests count again. A rebuild that still finds it files it again,
so it is looked at again.
