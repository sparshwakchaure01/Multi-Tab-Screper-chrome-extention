# SETUP.md — Installation & Usage Guide

This guide assumes no prior experience installing Chrome extensions from a folder.

## 1. Requirements

- Google Chrome (or a Chromium-based browser like Edge or Brave), version 110 or newer.
- No account, no API key, no internet connection required for the extension to run (you obviously need internet to load the career pages themselves).

## 2. Getting the project

You should have a folder named `multi-tab-job-scraper` (or a `.zip` file that extracts to one). If you have the `.zip` file, extract it somewhere you'll remember, e.g. your Desktop or Documents folder.

## 3. Open Chrome's extensions page

Type this into your address bar and press Enter:

```
chrome://extensions
```

## 4. Enable Developer Mode

In the top-right corner of that page, find the **Developer mode** toggle and switch it on. A new row of buttons will appear.

## 5. Load the extension

Click **Load unpacked**. In the file picker, select the `multi-tab-job-scraper` folder itself (the one containing `manifest.json`) — not a file inside it, the folder.

The extension should now appear in your extensions list with the name "Multi-Tab Job Scraper".

## 6. Pin the extension (optional but recommended)

Click the puzzle-piece icon in Chrome's toolbar, find "Multi-Tab Job Scraper" in the list, and click the pin icon next to it. Its icon will now always be visible in your toolbar.

## 7. Open the extension's window

Click the extension's toolbar icon. A dedicated window opens (not a small popup that disappears when you click away) — this is where you'll control scraping and see progress.

## 8. Open your career/job pages

In normal Chrome tabs, open all the career/job pages you want scraped — as many as you like. They can be different companies, different job boards, whatever you're interested in.

## 9. Make sure pages are ready

You don't need to do anything special — just having the tabs open is enough. The extension waits for each page to finish loading and briefly settle before it tries to extract anything.

## 10. Start scraping

In the extension window, click **Start Scraping**. You'll see:

- **Chrome tabs found** — how many of your open tabs are eligible to be scraped (browser-internal pages like `chrome://` tabs are automatically excluded).
- **Pages processed** — progress so far.
- **Jobs found** — running total.
- **Needs review** — pages where something job-like was found but confidence is low.
- **Failed** — pages that couldn't be processed at all.
- **Current** — the page currently being worked on.

## 11. Understanding SUCCESS

A page marked successful means the extension is reasonably confident the jobs it extracted are real — usually because it found a direct link to the job, structured job data on the page, or clear location/employment-type information.

## 12. Understanding REVIEW

A page marked for review means something job-like was found, but the extension isn't fully confident about it — for example, no direct job link and no location detected. These are included in your Excel file but flagged so you can double-check them yourself.

## 13. Understanding FAILED

A page marked failed means the extension could not identify any job listings on it, or could not process the page at all (it timed out, required a login, or had an unusual structure). These go in the separate "Problem Pages" sheet with the URL and a plain-English reason, so you can look at that page yourself if you want to.

## 14. You can close this window

Scraping runs in the background — you can close the extension's window (or even close some of the career-page tabs it hasn't gotten to yet, though obviously not the ones it's actively reading) and it keeps going. Reopen the window any time to check progress.

## 15. Stopping the scraper

Click **Stop** at any point. Tabs already in progress are allowed to finish (so you don't lose partial results), but no new tabs will be started. Everything collected so far remains available to export.

## 16. Exporting to Excel

Once you have some results (during or after a run), click **Export Excel**. Chrome will download a file named something like:

```
multi-tab-job-scraper-results-2026-08-17T12-30-00.xlsx
```

## 17. Finding the downloaded file

By default, Chrome saves downloads to your **Downloads** folder. You can see exactly where by opening Chrome's downloads page (`chrome://downloads`) and finding the file at the top of the list.

## 18. What to do with Problem Pages

Open the Excel file and look at the second sheet, "Problem Pages". Each row has the page's URL — if you want jobs from that page, the simplest option is to open it yourself and copy the information manually, since the extension has told you it couldn't do so reliably.

## 19. Basic troubleshooting

- **"Chrome tabs found" shows 0** — make sure you have actual webpage tabs open (not just `chrome://` pages or the extension's own window), then click Start again.
- **A page you expected to work is marked FAILED** — open the Problem Pages sheet to see why. Common reasons: the page requires login, shows a CAPTCHA, or the extension's heuristics didn't recognise its structure. This is expected behavior — the goal is an honest "couldn't do this" rather than a wrong guess.
- **Export Excel button is greyed out** — this means no jobs have been found yet; start a run first.
- **Nothing seems to happen after clicking Start** — open the extension window, wait a few seconds (opening tabs and waiting for pages to settle takes a little time), and check the "Current" line for progress.

## 20. Reloading the extension after making changes (developers only)

If you edit the source code, go back to `chrome://extensions`, find "Multi-Tab Job Scraper", and click the reload icon (a circular arrow) on its card. You do not need to do this for normal use — it's only relevant if you're modifying the code yourself.

---

No step in this guide requires an API key, an account, a payment, or editing any source file.
