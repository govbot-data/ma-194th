# Provenance: Massachusetts 194th General Court (2025-2026)

The live data repo for one session, still being updated. This file records where the data came from, so that a
reader can trace any bill, action or date back to the scrape that produced it.

    country:us/state:ma/sessions/194th/

| | |
|---|---|
| Bills (2026-12-12) | 11,980: H 5,734 · S 3,314 · HD 1,373 · SD 1,559 (HD/SD: dockets, filings not yet given a bill number) |
| Bills with roll-call votes | 0 |
| Bill scraper | govbot's API-based scraper, [openstates/openstates-scrapers#6138](https://github.com/openstates/openstates-scrapers/pull/6138), not yet merged upstream |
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

## Things to know

- **`first_seen` on everything added on 2026-12-12 is 2026-12-12** (when the load was committed), not the day
  each bill was filed or the action happened. The action's own date is in `action.occurred_at`.
- **No roll-call votes.** MA's vote scraper hasn't run here yet.
- **No daily runs yet.** The scraper runs by hand until the daily run on the API scraper is set up.
- **No `substance.jsonl` yet.** Text extraction for MA has to run on govbot's home runner (the state's site
  blocks GitHub's), which isn't connected to this repo yet.
- **31 docket folders (HD/SD) are no longer in the scrape** (most likely given bill numbers since). They stay
  as they were; nothing here deletes them.
- **Compared with OpenStates:** OpenStates counts about 19,400 bills for Massachusetts' 194th session because it
  keeps some 7,200 of them twice, once under the docket number they were filed with (such as HD 3297) and again
  under the bill number they were given later (H 1000); we count each bill once, so our ~12,000 covers the same
  bills. The API scraper's other known differences from OpenStates' current scraper (titles, PDF links, sponsor
  names) are listed in #6138.

Data license: CC BY 4.0 (credit Govbot, Chi Hack Night). Made by
[chihacknight/govbot](https://github.com/chihacknight/govbot).
