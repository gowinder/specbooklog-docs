# SpecBookLog documentation

Public documentation for [SpecBookLog](https://specbooklog.com) — a browser-local CSI MasterFormat spec book parser that turns a text-based spec book PDF into a submittal log, plus a two-revision addendum diff.

This repository contains documentation only. No product source code, no customer data, no credentials. The product itself is closed source and runs inside the browser tab.

## What SpecBookLog does

It reads the text layer of a spec book, finds the PART 1 SUBMITTALS articles, and builds a log row per submittal. Every row keeps the source page and paragraph reference, so a reviewer can jump back to the clause instead of re-reading the book.

- **Browser-local parsing.** The PDF is read with `FileReader` into a Web Worker and parsed there. Both tool routes ship a Content-Security-Policy with `connect-src 'none'`, so there is no upload endpoint to call even if the UI wanted one. Verified end-to-end on a production licence activation: 0 outbound requests, 0 CSP violations.
- **Deterministic, not probabilistic.** The parser canonicalises its result and hashes it. Parsing the same book twice produces the same SHA-256 fingerprint — no model, no sampling, no server round trip. On the seven real public Project Manuals below, the fingerprint was identical across two runs in all seven cases.
- **Page and paragraph read-back on every row.** The log prints its own read-back hit rate after each run: the share of extracted rows whose source page text actually contains the excerpt that was read.
- **Two-revision addendum diff.** ADDED / REMOVED / MODIFIED / UNCHANGED, with the page-offset delta and an HTML change report.
- **Exports in the shapes other tools ask for.** Procore official 21-column `.xlsx`, Autodesk Build 10-column CSV, clean Excel 8-column CSV.
- **Free tier that is actually usable.** The whole book is parsed, then you choose any 1–2 divisions to preview (at least 15 items, hard-capped at 25) with page read-back, gap lists and a watermarked `[PREVIEW]` CSV of the visible rows.

## Measured baseline

Three public books, 1,376 pages, one run each:

| Sample | Pages | Engine parse time | Items (QA off) | Items (QA on) | Page read-back | Low-text pages |
|---|---|---|---|---|---|---|
| CA DGS master spec | 255 | 1.07 s | 75 | 120 | 255 / 255 (100.00%) | 0 |
| Missouri OA spec book | 173 | 0.75 s | 44 | 52 | 173 / 173 (100.00%) | 4 |
| UFGS book, 20 chapters bound | 948 | 1.97 s | 487 | 488 | 99.59% | 0 |

Weighted page read-back across the three samples: **99.70%**.

A 36-row manual audit checked whether each row added by the QUALITY ASSURANCE toggle was strictly a submittal: **96.77%** strictly correct with the toggle off, **83.33%** with it on — which is why it is off by default, and why the number of excluded rows is always shown rather than silently dropped. Item-level recall on six hand-marked chapters was **81 / 81 (100%)**; that is a recall check on six chapters, not a coverage guarantee for the full set.

Seven real Project Manuals from Missouri OA's public bid listing (797, 541, 577, 528, 425, 268 and 262 pages) and six real addendum packets (3–11 pages) were parsed with the same engine. Comparing a 3–11 page partial packet as if it were a full book produces 279, 165, 141 and 86 false REMOVED rows on those packets; in partial-packet scope the same comparisons produce 0.

The time column above is engine-only, on one machine, one run each. Inside a Chromium tab the same books took 5.8–8.9 s (255p), 7.0–8.9 s (173p) and 11.7–29.0 s (948p). Both columns are a range, not a benchmark score, and they are not interchangeable. Method and the full `UNMEASURED` list: [BENCHMARK-METHODOLOGY.md](BENCHMARK-METHODOLOGY.md).

## What it does not do

- **Text-based PDFs only.** Scanned pages are detected by a text-density threshold and listed as `Low-Text / Possible Scan`. There is no OCR path in the product.
- **Addendum changes are detected at section level, not paragraph level.** A packet that reprints only part of a section still compares that section in full.
- **Item identity is section + category + title**, and the title is read from the requirement text — a typo fix reads as ADDED + REMOVED rather than MODIFIED.
- **Autodesk Build export is a 10-column CSV prepared for import review.** It is not an Autodesk certification and it is not a promise that the file imports without column mapping.
- **Not a compliance certification.** The log is a working artefact, not a legal opinion.
- Coverage beyond these thirteen public files and books larger than 948 pages is UNMEASURED, as are Firefox offline reload, browser memory ceilings, PWA install on Safari and Firefox, and mobile browsers.

## Documentation index

- [BENCHMARK-METHODOLOGY.md](BENCHMARK-METHODOLOGY.md) — samples, measurement method, determinism check and the `UNMEASURED` list.
- [PRIVACY-ZERO-UPLOAD.md](PRIVACY-ZERO-UPLOAD.md) — how the no-upload claim is implemented and how you can verify it yourself.
- [PROCORE-21-COLUMN-EXPORT.md](PROCORE-21-COLUMN-EXPORT.md) — the 21-column `.xlsx`, the 10-column Autodesk Build CSV and the clean 8-column Excel CSV.
- [ADDENDUM-DIFF-SCOPE.md](ADDENDUM-DIFF-SCOPE.md) — how two revisions are compared, what the scopes mean and what section-level detection implies.

## Pricing

- **Free:** whole book parsed; any 1–2 divisions previewed (15–25 items); page read-back; gap lists; watermarked `[PREVIEW]` CSV of the visible rows.
- **$69, one time:** every division, every item, the Procore official 21-column `.xlsx`, the Autodesk Build CSV and the clean Excel CSV for the whole book, and the addendum two-revision diff. No subscription, no per-seat fees, no account, no renewal. The licence is an ECDSA P-256 signature verified offline in the browser, which is why activation also works with the network off.
- **Refunds:** 14 days for a first purchase, no reason required, plus the EU / UK / AU statutory right of withdrawal, which is lost once the key has been used.

## Where to start

- Submittal log route: <https://specbooklog.com/spec-book-submittal-log>
- Addendum diff route: <https://specbooklog.com/addendum-diff>
- Measured benchmark, all thirteen files: <https://specbooklog.com/benchmarks/csi-spec-book-parser-benchmark>
- Verifying the zero-upload claim yourself: <https://specbooklog.com/guides/verify-offline-csi-spec-parsing>
- Importing into Procore and Autodesk Build: <https://specbooklog.com/guides/procore-autodesk-build-submittal-import>
- Pricing, free tier and licence recovery: <https://specbooklog.com/pricing>

## Licence of this repository

Documentation licensed under CC BY 4.0. The product itself is proprietary.

## Contact

support@specbooklog.com — support, refunds and procurement invoices.
