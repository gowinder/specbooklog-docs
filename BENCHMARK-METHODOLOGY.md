# Benchmark methodology

This file describes how the numbers on <https://specbooklog.com/benchmarks/csi-spec-book-parser-benchmark> were produced, what each metric means, and what has **not** been measured yet.

Nothing here is a coverage guarantee. Every figure is tied to a named sample and its page count.

## 1. Samples

### 1.1 Three public books (the headline table)

| # | Sample | Pages | Where it comes from |
|---|---|---|---|
| S1 | CA DGS master spec | 255 | California Department of General Services public master specification |
| S2 | Missouri OA spec book | 173 | Missouri Office of Administration public specification book |
| S3 | UFGS book, 20 chapters bound | 948 | Unified Facilities Guide Specifications, 20 chapters bound into one file |

Total: **1,376 pages**.

Each was parsed once with the production engine for the timing column, and once with the QUALITY ASSURANCE toggle on to produce the "Items (QA on)" column.

### 1.2 Seven real Project Manuals and six real addendum packets

From Missouri OA's public bid listing, seven native Project Manuals were parsed with the same engine:

797 / 541 / 577 / 528 / 425 / 268 / 262 pages.

Six real addendum packets of 3–11 pages were also parsed.

### 1.3 What is deliberately excluded

Commercial spec books, client files and any document that is not publicly distributable are not part of any published sample. Third-party software is not tested in this repository.

## 2. Metrics

### 2.1 Page read-back

Read-back is the only quality metric that can be computed without human judgement:

> For every extracted row, does the source page text actually contain the excerpt the parser read?

The app prints its own read-back hit rate after every run. Weighted across the three public samples the figure is **99.70%**.

Per sample:

| Sample | Page read-back |
|---|---|
| CA DGS master spec (255p) | 255 / 255 (100.00%) |
| Missouri OA spec book (173p) | 173 / 173 (100.00%) |
| UFGS book, 20 chapters bound (948p) | 99.59% |

Read-back measures whether a row is traceable to its source text. It does **not** measure whether the row is a submittal. That is what the manual audit below is for.

### 2.2 The 36-row manual audit and the QUALITY ASSURANCE toggle

A 36-row manual audit checked whether each row added by the QUALITY ASSURANCE toggle was strictly a submittal:

| Mode | Strictly correct |
|---|---|
| QUALITY ASSURANCE off | **96.77%** |
| QUALITY ASSURANCE on | **83.33%** |

This is why the toggle is off by default, and why the number of excluded rows is always displayed instead of being silently dropped.

### 2.3 Six-chapter recall audit

On six hand-marked chapters, item-level recall was **81 / 81 (100%)**.

This is a recall check on six chapters. It is not a coverage guarantee for the full 1,376 pages, and it is not a promise about any other book.

### 2.4 Items per sample

| Sample | Items (QA off) | Items (QA on) | Low-text pages |
|---|---|---|---|
| CA DGS master spec (255p) | 75 | 120 | 0 |
| Missouri OA spec book (173p) | 44 | 52 | 4 |
| UFGS book, 20 chapters bound (948p) | 487 | 488 | 0 |

Low-text pages are pages detected by a text-density threshold and listed as `Low-Text / Possible Scan`. They are reported, never guessed at.

## 3. Determinism

The parser canonicalises its result and hashes it. Parsing the same file twice produces the same canonical SHA-256 fingerprint — there is no model, no sampling and no server round trip in the path.

The seven real public Project Manuals were each parsed twice. The canonical SHA-256 was identical on both runs in **all seven** cases. The app prints the fingerprint after every parse so the check can be repeated independently.

## 4. Two time columns that are not interchangeable

### 4.1 Engine parse time

Measured on one machine, one run each, on the extracted sample:

| Sample | Engine parse time |
|---|---|
| CA DGS master spec (255p) | 1.07 s |
| Missouri OA spec book (173p) | 0.75 s |
| UFGS book, 20 chapters bound (948p) | 1.97 s |

### 4.2 In-browser time

Measured in a Chromium tab on the same machine, Apple silicon, a single run each:

| Sample | In-browser time |
|---|---|
| CA DGS master spec (255p) | 5.8–8.9 s |
| Missouri OA spec book (173p) | 7.0–8.9 s |
| UFGS book, 20 chapters bound (948p) | 11.7–29.0 s |

Both columns are a range of observations, not a benchmark score. Engine time excludes PDF text extraction and UI work; in-browser time includes both. Quoting one as the other would be wrong.

### 4.3 Real-machine smoke results

Cross-environment smoke runs are published on the site's pricing page under "Verified Environments", each with its date. They are a small parse of a fixed sample on each OS and browser, not a re-run of the full benchmark.

## 5. Partial addendum packets

Comparing a 3–11 page partial packet against a full book, as if the packet were a full book, produces **279, 165, 141 and 86** false REMOVED rows on those four packets. Switching the comparison to the `Partial Addendum Packet` scope produces **0** on the same comparisons.

The default scope in the UI is `Partial Addendum Packet`, with a plain-text explanation of what that means. Details: [ADDENDUM-DIFF-SCOPE.md](ADDENDUM-DIFF-SCOPE.md).

## 6. Whole-book revision comparison

R2502-01, whole-book replacement, 541 pages → REBID 577 pages:

| Result | Count |
|---|---|
| ADDED | 2 |
| REMOVED | 9 |
| MODIFIED | 4 |
| UNCHANGED | 289 |

Page offset range: +8 … +24.

Of the nine REMOVED rows, four come from one whole section (14 55 00) being deleted, and one comes from a typo fix being read as ADDED + REMOVED rather than MODIFIED — item identity is `csi_section + category + item title`, and the title is read from the requirement text.

## 7. UNMEASURED

The following are **UNMEASURED**. They are not claimed anywhere, implicitly or otherwise:

- Coverage beyond the thirteen public files listed in §1 (three books, seven Project Manuals, six addendum packets).
- Books larger than 948 pages.
- Layouts that differ structurally from the samples above.
- Any imported-from-CAD spec book, any book whose PART 1 SUBMITTALS articles are not text.
- Firefox offline reload.
- Browser memory ceilings and peak memory on large books.
- PWA installation on Safari and on Firefox.
- iOS and Android mobile browsers.
- Accuracy on scanned pages beyond detecting and listing them as low-text.

## 8. Reproducing a check

1. Open <https://specbooklog.com/spec-book-submittal-log>.
2. Load a text-based spec book you own.
3. Read the read-back hit rate and the canonical SHA-256 fingerprint printed after the run.
4. Re-run the same file and compare the fingerprint.
5. Watch the browser's Network panel during the run to confirm no file upload occurs ([PRIVACY-ZERO-UPLOAD.md](PRIVACY-ZERO-UPLOAD.md)).
