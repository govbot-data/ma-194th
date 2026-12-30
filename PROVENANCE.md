# Provenance: Massachusetts 194th General Court (2025-2026)

The live data repo for one session, still being updated. This file records where the data came from, so that a
reader can trace any bill, action or date back to the scrape that produced it.

    country:us/state:ma/sessions/194th/

| | |
|---|---|
| Bills (2026-12-30) | 12,122: H 5,759 · S 3,331 · HD 1,418 · SD 1,614 (HD/SD: dockets, filings not yet given a bill number) |
| Bills with roll-call votes | 0 |
| Bill scraper | govbot's API-based scraper, [openstates/openstates-scrapers#6138](https://github.com/openstates/openstates-scrapers/pull/6138), not yet merged upstream; since 2026-12-30 from image `ghcr.io/govbot-openstates-scrapers/openstates-scrapers@sha256:8d2feb827…` (`scrapers/ma/bills.py` from [`effc29091`](https://github.com/tamara-builds/openstates-scrapers/commit/effc29091075af4197de895117a4e79479286292)) |
| Raw scrapes | [`govbot-openstates-scrapers/ma-194th-scraper`](https://github.com/govbot-openstates-scrapers/ma-194th-scraper) |

## Where the data came from, in order

1. **Seed, 2026-11-28:** 11,287 bills copied unchanged from
   [`govbot-history/ma-legislation-data`](https://github.com/govbot-history/ma-legislation-data) at
   [`c31aa5dd`](https://github.com/govbot-history/ma-legislation-data/tree/c31aa5dd9a6deefe2fde5d14dabd4141cc2df7fe)
   (see `SEED.md`). That history came from OpenStates' page-based scraper. **Its Senate bills were last updated
   on 2026-08-07.**
2. **OpenStates' page-based scraper, 2026-12-05/06** (`openstates/scrapers:latest`, govbot's home runner): the
   run hit the 24-hour limit after part of the House list, with no Senate bills. Its auto-saves added 591 action
   lines to 123 House bills and 1 new bill.
3. **Fresh repo, 2026-12-12** ([`8ac4c5d5`](https://github.com/govbot-data/ma-194th/commit/8ac4c5d5b4954ef6010ba379609fc846c7bfdcc1)):
   this repo was recreated from the old one with its data unchanged; the originals (PDFs and their text) moved to
   `refs/govbot/files`.
4. **2026-12-12, a page-based run** was cancelled after about an hour (it couldn't finish within the limit). Its
   auto-saves changed no data here.
5. **2026-12-12, one-time load of the 2026-12-07 API scrape:**
   - Scraped on govbot's home runner 2026-12-06 23:54 to 2026-12-07 12:34 UTC: `ma bills session=194th
     --scrape`, no votes. Image `openstates/scrapers@sha256:2bd772594398…` (upstream `ca6b4f69b`, 2026-12-04) with
     `scrapers/ma/bills.py` from
     [`tamara-builds/openstates-scrapers@09ec1eb1a`](https://github.com/tamara-builds/openstates-scrapers/commit/09ec1eb1a)
     (branch `ma-api-scraper`, the API scraper).
   - **One change before loading:** the action texts went through the spacing rule of the scraper's next commit,
     `effc29091` (`action_text`, `scrapers/ma/bills.py` lines 381-382), so they match the bill page's roll-call
     spacing, as the daily scraper will save them: `re.sub(r"(-+ ?see) (Roll Call #)", r"\1   \2")`, then
     `re.sub(r"(YEA and NAY No\. \d+)\)", r"\1 )")`. 290 texts in 123 bills changed, whitespace only. Every
     other file is as scraped.
   - Committed by hand to the scraper repo as
     [`139cc1c0`](https://github.com/govbot-openstates-scrapers/ma-194th-scraper/commit/139cc1c01367cf092d52eb12e9f23e211ce2d4dc)
     (outside the scrape action, so there's no manifest or archive release for it), then formatted by
     [run 48948279682](https://github.com/govbot-data/ma-194th/actions/runs/48948279682) into
     [`402225f0`](https://github.com/govbot-data/ma-194th/commit/402225f04307ab877436b079843f9effe6297b67).
   - It added **692 bills** and **1,970 action lines** (the Senate's actions since August, among others), logged
     28 actions whose wording differs from the seed's (e.g. "Rules Suspended" now reads "Rules suspended"), and
     replaced 156 placeholder titles ("Amendment S.2808") with the bills' real titles.
   - **The state auditor lists this as "692 new bills" on 2026-12-12.** It's a catch-up of bills filed since the
     seed, not one day's filings.
6. **2026-12-30, two runs of the API scraper** on govbot's home runner, bills only, both from image
   `ghcr.io/govbot-openstates-scrapers/openstates-scrapers@sha256:8d2feb8277cb…` (upstream of 2026-12-04 with
   `scrapers/ma/bills.py` from
   [`effc29091`](https://github.com/tamara-builds/openstates-scrapers/commit/effc29091075af4197de895117a4e79479286292),
   the commit whose spacing rule item 5 applied by hand):
   - [Run 52691993063](https://github.com/govbot-openstates-scrapers/ma-194th-scraper/actions/runs/52691993063),
     06:07 to 08:05 UTC: the registry refused the image pull (the repo had no access to the private image yet), so
     it ran the home runner's copy of the same digest. Formatted into
     [`c11b6c1c`](https://github.com/govbot-data/ma-194th/commit/c11b6c1c): **142 new bills** (H 25 · S 17 ·
     HD 45 · SD 55) and **727 action lines** in 289 bills; nothing removed.
   - [Run 52724370532](https://github.com/govbot-openstates-scrapers/ma-194th-scraper/actions/runs/52724370532),
     09:47 to 11:34 UTC, after the scrape logs in to the registry: pulled the same digest, 12,084 bills, no new
     bills or actions ([`9281f139`](https://github.com/govbot-data/ma-194th/commit/9281f139) holds only text
     extraction's timestamps and files).
   - **Nothing was scraped between 2026-12-07 and 2026-12-30**, so the first run is a 23-day catch-up, not one
     day's filings.

## Things to know (2026-12-30)

- **`first_seen` is the day a bill or action reached this repo**, not the day it was filed or happened: 2026-12-12
  for the 692 bills and 1,970 action lines of the one-time load, 2026-12-30 for the 142 bills and 727 action
  lines of the first run after a 23-day gap. The action's own date is in `action.occurred_at`.
- **Senate bills weren't updated from 2026-08-07 until the 2026-12-07 scrape** (loaded 2026-12-12). Both chambers
  are in every scrape since.
- **No roll-call votes.** MA's vote scraper hasn't run here yet; no bill has a `vote_event_logs.jsonl`.
- **The scraper still runs by hand.** The last run was on 2026-12-30, on govbot's home runner with the API scraper:
  12,084 bills. Formatting and text extraction run daily and pick up whatever the last scrape holds.
- **Every bill has a `substance.jsonl`** (12,122 on 2026-12-30), built by text extraction on govbot's home runner.
  The bill's PDF is the source: the bill page's HTML text is only a preview, cut after the first section on long
  bills. Amendment texts aren't collected yet.
- **38 docket folders (24 HD, 14 SD) are no longer in the scrape** (most likely given bill numbers since). They stay
  as they were; nothing here deletes them.
- **Compared with OpenStates:** OpenStates counts about 19,400 bills for Massachusetts' 194th session because it
  keeps some 7,200 of them twice, once under the docket number they were filed with (such as HD 3297) and again
  under the bill number they were given later (H 1000); we count each bill once, so our ~12,000 covers the same
  bills. The API scraper's other known differences from OpenStates' current scraper (titles, PDF links, sponsor
  names) are listed in #6138.

Data license: CC BY 4.0 (credit Govbot, Chi Hack Night). Made by
[chihacknight/govbot](https://github.com/chihacknight/govbot).
