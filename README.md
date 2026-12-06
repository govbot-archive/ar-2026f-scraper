# Arkansas legislature: 2026 Fiscal Session, raw scrape (archived)

**Archived. Nothing runs here.** This repo holds the raw output of the one OpenStates scrape of this finished
session, run on 2026-11-29 after the session had ended. It is not the data most people want:
**for the bills, votes and text, use [`govbot-archive/ar-2026f`](https://github.com/govbot-archive/ar-2026f)**, which was formatted from this scrape.
Its README lists what is missing; its [PROVENANCE.md](https://github.com/govbot-archive/ar-2026f/blob/HEAD/PROVENANCE.md) says how the
scrape was run, formatted and checked.

## What this repo is
- The scrape: run [46284614613](https://github.com/govbot-archive/ar-2026f-scraper/actions/runs/46284614613), 2026-11-29, on a GitHub-hosted runner: OpenStates' `ar` scraper, `bills`. Its output is commit [`2404a53f`](https://github.com/govbot-archive/ar-2026f-scraper/tree/2404a53fafbf44edb9ac2e2c76deb4a07dbc9249); nothing was scraped after it.
- It was `govbot-openstates-scrapers/ar-2026f-scraper` until 2026-12-06, when it moved here with the data repo.
  Its workflows were removed before the move; they stay in the git history.
- Kept as the source the data repo was built from, so the formatting can be checked or redone.

## Layout
- `_data/ar/`: the scraper's JSON files, as OpenStates wrote them (one file per bill, vote event and so on).
- `.windycivi/`: the pipeline's own bookkeeping from the scrape (warning history).

Part of [Govbot](https://github.com/chihacknight/govbot) (Chi Hack Night).
