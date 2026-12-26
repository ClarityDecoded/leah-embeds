# STATUS — leah-embeds

> Living status file. **Claude: keep this current.** After any change that ships,
> update "Current state" / "Known issues / watch list" as needed and add a dated
> entry to the top of the Change log. Keep it short and factual.

_Last updated: 2026-12-26_

## What this is
Content host for the Framer embeds on schoolforsacredstorytelling.com. Framer
pages hold a one-line loader; content lives here and deploys via GitHub Pages.
See `README.md` (full workflow) and `CLAUDE.md` (rules).

## Current state — LIVE & healthy
- 5 pages, desktop + mobile:
  `/deep-story` (10 blocks), `/luminaries` (17), `/soul-stories` (17),
  `/soul-story-council` (11), `/events` (1). 56 blocks total.
- `events` is a new single-module page (upcoming gatherings list). Its featured
  artwork is hosted in-repo at `assets/your-story-of-change.png` (served from
  GitHub Pages), not framerusercontent. Framer needs the loader snippet
  `<div data-cd-embed="events"></div>` added to its Events page.
- Deployed build version `v`: **20260727042143** (run
  `curl -s https://claritydecoded.github.io/leah-embeds/site.json` for current).
- Repo is clean and in sync with `origin/main`; nothing pending.
- Embeds auto-size and grow to fit in Framer; no collapse, no gaps.
- All links verified working (200). Integration Journey link wired to
  `https://webweaving-llc.thrivecart.com/soul-stories-integration/`.
- Full-width feature images capped at **900px** on wide screens; Soul Story
  Council banner centered.
- Repo is self-contained (`source/` is source of truth), fully documented
  (`CLAUDE.md`, `README.md`, this file), and shared with collaborator
  `lambchopstory` (write access).

## Known issues / watch list
- None open.
- Watch: on a fresh load, top hero/banner images can flash blank for a beat while
  the framerusercontent.com CDN image loads — cosmetic, self-resolves.
- Watch: `loader.js` now RESERVES the embed's height up front (see change log
  2026-08-04). First-ever visit at a given width still shows a brief estimate
  (block count × 950px) before settling; repeat visits reserve the exact cached
  height instantly. Cache is per-slug + viewport-width bucket in localStorage.

## Open ideas / possible next steps (not started)
- Optionally tune the 900px image cap (tighter ~760px, or exclude the Soul Stories
  / Council full-bleed heroes) — pending owner preference.
- Optional custom domain (e.g. embeds.claritydecoded.com) instead of github.io.

## Deploy facts
- Push to `main` → GitHub Pages rebuilds automatically (~1 min).
- After editing `source/`, always run `python3 build.py` before committing.
- Global behavior: `loader.js` (embed load/size/height) and `build.py` WRAPPER
  `<style>` (per-block head styles + image cap).

## Change log (newest first)
- **2026-12-26** — Events: removed "Your Story of Change Program" (6-week Tuesday listing) from `events-data.json`.
- **2026-12-26** — Soul Stories: added a top "Open My Story" button under the hero (same Simplero link as the closing one). Events: Jan 10 retreat moved to the top of `events-data.json`.
- **2026-12-24** — Myth, Magic & Medicine moved: `events-data.json` entry now shows
  "New date coming soon" (custom date text) with no register button; Jan 17 removed.
- **2026-12-24** — Luminary Circles dates updated (`source/luminaries.html`):
  Wednesdays 5-7pm Pacific on Zoom; Feb 10, 17, 24, Mar 17, 24, 31, Apr 7, 14.
  Removed the old Aug/Oct dates, "scheduled before August 8th", and the 11am-1pm
  lines (x2). Closing line now reads "Registration open December 26 - January 15."
- **2026-08-04** — Fixed the "footer appears first, then the embed loads and
  shoves it down" flash on the embed pages (Soul Stories et al.), reported on all
  devices. `loader.js` now reserves the embed's vertical height BEFORE the blocks
  load, so Framer lays the footer out in the right place from first paint:
  instantly from a per-slug + viewport-width height cached in localStorage on the
  previous visit (exact), or on a first visit from a block-count × 950px estimate
  once the manifest arrives. On settle it drops the reservation to the exact
  content height and re-caches. Loader-only change (no `build.py` run / no
  version bump needed). Gotcha found & fixed during this work: the width bucket
  must come from `window.innerWidth` (stable) not `documentElement.clientWidth`
  (reads a transient value mid-layout), and the cache key is captured once at
  mount so the read and write keys always agree — otherwise the cache missed
  every visit.
- **2026-07-29** — New `events` page/slug: single "Upcoming Gatherings" module
  listing Deep Story, Soul Story Council, Luminary Circle, Your Story of Change
  (featured, artwork `assets/your-story-of-change.png`, "coming soon"), and
  Monthly Membership ("coming soon"). Registered slug in `build.py`; added
  `assets/`. Also on 07-29: Luminary CTAs → discovery-session booking link;
  Luminary tuition $1,777→$1,333; Earth Altars credit added to Luminary + Council
  footers; reduced Luminary tree-of-life (500→300px) and ginkgo mandala (−40%);
  Council banner → "We gather on the full moon" (price removed); Council schedule
  reworked to Full Moon dates + "next gathers on the full moon"; Ariel Spilsbury
  quote reworded on Soul Stories + Luminaries.
- **2026-07-27** — Docs refresh for smooth handoff: added "Good to know / gotchas"
  to `CLAUDE.md` (version-only diffs are noise & safe to discard; GitHub Desktop +
  terminal path; live-version check) and synced this file.
- **2026-07-27** — Centered the Soul Story Council banner image: added
  `.banner-figure` to the centering selector in `build.py` WRAPPER so the
  900px-capped hero centers instead of hugging the left edge.
- **2026-07-26** — Added `CLAUDE.md` + this `STATUS.md`; invited `lambchopstory`
  (write); made repo self-contained by bundling `source/` and rewiring `build.py`.
- **2026-07-26** — Capped full-width feature images at 900px (`!important` in
  `build.py` WRAPPER) so hero/banner images don't balloon on wide desktops.
- **2026-07-26** — Wired the Integration Journey placeholder to the ThriveCart URL.
- **2026-07-26** — Fixed live-embed rendering: neutralize Framer flex wrapper,
  explicit iframe width, body-based height measurement, and post `{embedHeight}`
  to Framer (re-asserted ~30s) so embeds grow to fit. Full QA pass across 4 pages.
- **2026-07-26** — Initial build: split 4 source pages into 55 isolated per-block
  iframes + `loader.js`; repo created and GitHub Pages enabled.
