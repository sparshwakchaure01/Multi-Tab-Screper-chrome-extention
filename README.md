# Multi-Tab Job Scraper- by Sparsh

## **Developer: Sparsh**

Multi-Tab Job Scraper is a Chrome extension that scrapes job listings from many career/job pages you already have open as browser tabs — open 10, 50, or 100 career pages, click Start, and it works through them in a controlled queue, extracting job listings from each one using local, deterministic heuristics (no AI, no external API). When it finishes, it exports everything to a single Excel (`.xlsx`) file with one row per job, and separately lists any pages it could not reliably process so you can check them by hand. It runs entirely on your machine: no API key, no account, no paid service, and no data leaves your browser except the Excel file you choose to save.

## Contents

- [Overview](#overview)
- [How It Works](#how-it-works)
- [Architecture](#architecture)
- [Extraction Engine](#extraction-engine)
- [Multi-Tab Processing](#multi-tab-processing)
- [Dynamic Content, Infinite Scroll, Load More, Pagination](#dynamic-content-infinite-scroll-load-more-pagination)
- [Duplicate Detection](#duplicate-detection)
- [Confidence System: SUCCESS / REVIEW / FAILED](#confidence-system-success--review--failed)
- [Excel Output](#excel-output)
- [Problem Pages](#problem-pages)
- [Error Handling & Reliability](#error-handling--reliability)
- [Limitations](#limitations)
- [Privacy](#privacy)
- [Permissions](#permissions)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Testing](#testing)

## Overview

You install the extension, open your career-page tabs the normal way, open the extension's own window, and press Start. It looks at your currently-open tabs, works through them a few at a time, and tries to identify job listings on each page using structural and semantic analysis of the page's HTML — not a fixed list of CSS selectors for specific websites. Pages it's confident about are marked `SUCCESS`; pages where it found something job-like but isn't sure about are marked `REVIEW`; pages it couldn't make sense of are marked `FAILED` and recorded separately with the reason. At the end, you get one Excel file with a `Scraped Jobs` sheet and a `Problem Pages` sheet.

## How It Works

1. You open your career-page tabs in Chrome as normal.
2. You open the extension's window (click its toolbar icon) and press **Start Scraping**.
3. The extension queries your open tabs, filters out pages it can't operate on (browser internal pages, `chrome://` pages, etc.), and queues the rest.
4. It processes a controlled number of tabs at a time (not all at once), injecting a local extraction script into each.
5. Each page is analyzed: structured job data (JSON-LD) is checked first, then the page is scanned for repeated "job card" structures, then — if nothing else worked — checked for a single-job-page pattern.
6. If the page appears to load more jobs via infinite scroll or a "Load More" button, the extension tries those, within safe limits. If it detects legitimate pagination, it follows a bounded number of pages.
7. Every job found is deduplicated against everything already collected (by job URL first, otherwise by title + company + location).
8. When done (or when you press Stop), press **Export Excel** to download the results.

## Architecture

Manifest V3 extension:

- **`src/background/`** — the background service worker. `state.js` is the single source of truth for run state, held in `chrome.storage.local` (not just in memory) so a service-worker restart doesn't silently lose results. `queue.js` discovers tabs, runs the concurrency-limited processing loop, drives pagination, and isolates per-tab failures. `background.js` wires up messaging, the UI window, and a resilience alarm.
- **`src/content/`** — `content.js`, injected fresh into each tab for each processing step. Orchestrates one extraction pass: wait for the page to be ready, run extraction, try scroll/load-more, detect pagination, and report back.
- **`src/extraction/`** — the local heuristic engine (`engine.js`), semantic field detection (`fields.js`), and JSON-LD structured-data reading (`structuredData.js`). Pure DOM/text analysis; no network calls.
- **`src/export/`** — `exportExcel.js`, which builds the `.xlsx` workbook (via the bundled SheetJS library) and triggers the download. Runs in the UI page, since it needs a real DOM.
- **`src/ui/`** — the extension's dedicated window (not a popup that disappears). Polls the background service worker for state and reflects it.
- **`lib/`** — the bundled SheetJS (`xlsx.full.min.js`) library, fetched once via npm and included locally so the extension has no runtime dependency on a CDN (required for Manifest V3's content-security policy, and for the zero-cost/offline design).

## Extraction Engine

The engine does not depend on any single website's CSS classes. For each page it combines several signals:

- **Structured data first**: if the page publishes `schema.org` `JobPosting` JSON-LD, that's used directly (validated before use — a title, and an org/type check).
- **Repeated-structure detection**: it looks for groups of sibling elements sharing the same tag/child-structure "shape", scores each candidate group on things like the presence of a job-like link, a heading, employment-type wording, and penalizes anything that looks like navigation, a footer, or a cookie banner. The best-scoring group is treated as the job list.
- **Semantic field detection**: local keyword tables recognise different wordings for the same field (e.g. "Position", "Role", "Opening" all map to job title; "Work Location", "Office", "Based In" all map to location) without assuming exact wording.
- **Single-job-page fallback**: if no repeated list is found, the engine checks whether the page itself describes one job (an `<h1>` title plus "Apply"/"Responsibilities"/"Qualifications" wording).
- **Company name detection**: from `og:site_name`, an `Organization` JSON-LD block, the page title, or the domain name, in that order.

All of this is deterministic JavaScript — no AI model is used to decide what a page contains.

## Multi-Tab Processing

Tabs are processed through a queue with a concurrency limit of 4 at a time (not exposed as a setting — chosen for Chrome stability, not raw speed). Each tab's processing is wrapped so that a crash, a timeout, an inaccessible page, or an unexpected structure on one tab cannot stop the others. `chrome://`, extension pages, `file://`, and similar browser-restricted pages are filtered out before the queue even starts.

## Dynamic Content, Infinite Scroll, Load More, Pagination

- **Dynamic content**: the extraction script waits for the page to finish loading and briefly watches for DOM changes to settle before analyzing a JavaScript-rendered page, with a bounded timeout — it never waits forever.
- **Infinite scroll**: if the page looks job-related, the extension scrolls in controlled steps, re-extracting after each one, and stops once two consecutive scrolls produce no new jobs and no page-height change (capped at 6 iterations either way).
- **Load More**: the extension looks for buttons matching common "Load More / Show More / More Jobs" wording (excluding anything inside `<nav>`/`<footer>`), clicks up to 5 times, and stops the moment a click produces no new jobs.
- **Pagination**: it looks for a "Next" control with a real link. Visited URLs are tracked per tab-chain, so a page linking back to an already-visited URL stops the chain rather than looping. Pagination is capped at 4 additional pages per tab, and an absolute 100-second budget applies to a tab's entire chain (including pagination) so one difficult site can't stall the queue.

## Duplicate Detection

Jobs are deduplicated centrally in the background service worker as they're collected, across pagination, Load More, scrolling, and separate tabs. The preferred identifier is the normalized job URL (tracking parameters stripped, trailing slash normalized); when no job URL is available, a fingerprint of title + company + location is used instead.

## Confidence System: SUCCESS / REVIEW / FAILED

Every page result is one of:

- **SUCCESS** — the engine is reasonably confident the extracted jobs are real job listings (backed by a job URL, JSON-LD, or clear location/employment-type signals).
- **REVIEW** — something job-like was found, but confidence is low (e.g. no job link and no location/employment-type signal at all). Shown in the Excel file so you can check it manually — never silently treated as correct.
- **FAILED** — no job-like content could be reliably identified, or the page could not be processed at all (timeout, script error, page never became a job page). Recorded in the Problem Pages sheet with the URL and reason.

The extension does not report `SUCCESS` just because a script ran without throwing — it reports `SUCCESS` only when it actually found data it's confident about.

## Excel Output

One `.xlsx` file, two sheets:

**Scraped Jobs** — Status, Confidence, Job Title, Company, Location, Employment Type, Department, Job URL, Source Page URL, Description. One row per job. Column widths are set, an autofilter is applied, and Job URL / Source Page URL cells are real clickable hyperlinks.

**Problem Pages** — Source URL, Page Title, Status, Problem Type, Problem Details. One row per page that could not be reliably scraped.

**Known limitation, found during testing:** the bundled SheetJS library (its free/community edition) can write column widths, autofilter, and hyperlinks correctly, but it cannot write frozen header rows or cell background colors — those require the paid "Pro" edition of SheetJS. Rather than fake this, the header row is not frozen, and REVIEW/FAILED status is shown as a clear text label (e.g. "REVIEW – check manually") instead of a colored cell. If you want a frozen header, you can add one yourself in Excel via View → Freeze Panes after opening the file.

## Problem Pages

Every page the extension couldn't process ends up here with one of: `TIMEOUT`, `NO_JOB_LISTINGS`, `SCRIPT_ERROR`, `ACCESS_RESTRICTED`, or `NAVIGATION_FAILED` (used when a tab was closed mid-processing), plus a human-readable explanation and the page's URL so you can go check it yourself.

## Error Handling & Reliability

- All state (queue, jobs found, problems, progress) lives in `chrome.storage.local`, not just in memory, so a Manifest V3 service-worker restart does not wipe out an in-progress or completed run. A periodic alarm (every minute) checks for and resumes an interrupted run; any tabs that were mid-processing when the worker died are requeued.
- Closing the extension's window does not stop or corrupt a run — scraping happens entirely in the background service worker.
- Stopping a run stops new tabs from starting but lets in-flight tabs finish safely; collected results are never discarded.
- The extension never closes your tabs.
- This was tested with a simulated Chrome environment (see [Testing](#testing)) including a genuine bug found and fixed during that testing: pressing Stop while tabs were still in-flight could leave the run stuck in a "stopping" state indefinitely. It's fixed and covered by a regression test.

## Limitations

This cannot scrape every website perfectly — that's not realistic for any heuristic, selector-free approach. It's built to reliably extract accessible job data from a broad range of career/job page structures, and to clearly flag (rather than guess at) the pages it can't handle confidently. Known constraints:

- Pages requiring login, or protected by CAPTCHA, are recorded as problem pages — the extension does not attempt to bypass either.
- Cross-origin iframes are not inspected (browser security prevents this from any extension).
- If a service-worker restart interrupts a tab that's mid-pagination, that specific tab's pagination-loop-protection history is not preserved across the restart (the tab is simply reprocessed from its current page); this cannot cause an infinite loop, only, at most, one already-seen page being revisited.
- Company-name detection can fall back to the page's domain name when no better signal (structured data, `og:site_name`) is available, which is occasionally imprecise for pages hosted on a shared careers platform.

## Privacy

Scraped data stays on your machine (in the extension's local storage) until you export it yourself. There is no telemetry, no analytics, and no external server — this was verified directly against the source in the final audit (see [Testing](#testing)).

## Permissions

- `tabs` — to see what career pages you have open and their titles/URLs.
- `scripting` — to inject the extraction script into your open tabs.
- `storage` — to persist run state and results locally.
- `alarms` — for the periodic resilience check that resumes an interrupted run.
- `downloads` — to save the exported Excel file.
- `host_permissions` (`http://*/*`, `https://*/*`) — needed to run the extraction script on whatever career pages you have open; this is not used for anything else, and every permission above was checked against actual usage in the source before release.

## Project Structure

```
multi-tab-job-scraper/
├── manifest.json
├── README.md
├── SETUP.md
├── assets/                  icons
├── lib/                     bundled SheetJS (xlsx.full.min.js) + its license
└── src/
    ├── background/          service worker: state.js, queue.js, background.js
    ├── content/              content.js — per-tab extraction orchestrator
    ├── extraction/           engine.js, fields.js, structuredData.js
    ├── export/               exportExcel.js
    └── ui/                   ui.html, ui.css, ui.js
```

## Installation

See [SETUP.md](SETUP.md) for full step-by-step instructions.

## Testing

Because this runs inside real Chrome tabs, the automated testing in this build was split into what's realistically testable outside a browser and what needs manual verification in Chrome:

- **Extraction engine** — tested against 5 representative HTML fixtures (repeated job cards, a JSON-LD `JobPosting`, a single-job page, a table-based listing, and a blog page as a false-positive control) using jsdom. 28/28 checks passed, including a check that the blog page is correctly *not* classified as a job listing.
- **Excel export** — tested end-to-end against the real export module: correct sheet names/columns, no column shifting, Unicode and special characters preserved, working hyperlinks, autofilter, an empty-data case, and a 1,000-row stress test (completed in well under a second with no data loss). 23/23 checks passed.
- **Background queue logic** — tested with a mocked Chrome extension API covering restricted-tab filtering, concurrency limits actually being respected under load, cross-tab duplicate merging, Stop behavior (in-flight tabs finish, no data loss), pagination loop protection, a tab being closed mid-processing, a stale message from a previous run being correctly ignored, service-worker-restart recovery, and the real 25-second per-page timeout path (via simulated fake timers). 28/28 checks passed. **This testing found and fixed a genuine bug**: pressing Stop while tabs were still in-flight could leave the run stuck in "stopping" forever; the fix and a regression test are both in this build.
- **What still needs real-Chrome verification**: actual rendering/scroll/click behavior on live, JavaScript-heavy career sites, real service-worker suspension timing under Chrome's actual MV3 lifecycle, and the download flow through `chrome.downloads`. These depend on the real browser environment and could not be exercised in this build environment.

No paid service, API key, or manual code editing is required to use this extension.
