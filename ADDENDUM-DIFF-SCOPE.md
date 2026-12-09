# Addendum diff scope

The addendum diff compares two revisions of the same spec book and classifies every submittal row. This page describes the result classes, the scope switch, and what section-level detection means in practice.

## 1. Result classes

| Class | Meaning |
|---|---|
| ADDED | The row exists in the new revision and not in the old one |
| REMOVED | The row exists in the old revision and not in the new one |
| MODIFIED | The row exists in both, and its content changed |
| UNCHANGED | The row exists in both and the content is equivalent |

Alongside the classes the diff reports the **page-offset delta** (how far the same section moved between revisions) and produces an **HTML change report** you can send to a reviewer.

Item identity is `csi_section + category + item title`, and the title is read from the requirement text. The direct consequence: if a typo in a title is fixed, the diff reports **ADDED + REMOVED** rather than MODIFIED. That is a limitation of identity by title, stated up front rather than papered over.

## 2. Scope: full book vs partial packet

An addendum packet is often a 3–11 page excerpt that reprints only part of a section set. Comparing it against a full book as if it were a full book produces false REMOVED rows for every row that the packet simply did not reprint.

Measured on four real public addendum packets:

| Scope used | False REMOVED rows (packets of 3–11 pages) |
|---|---|
| Treated as a full book | 279 / 165 / 141 / 86 |
| `Partial Addendum Packet` scope | 0 / 0 / 0 / 0 |

The default scope in the UI is `Partial Addendum Packet`, with a plain-text explanation of what the scope does. The numbers above are also published on <https://specbooklog.com/benchmarks/csi-spec-book-parser-benchmark>.

## 3. Two revisions, whole book

For a whole-book replacement, the scope is the full book. A measured example, R2502-01:

| Item | Value |
|---|---|
| Old revision | 541 pages |
| New revision (REBID) | 577 pages |
| ADDED | 2 |
| REMOVED | 9 |
| MODIFIED | 4 |
| UNCHANGED | 289 |
| Page offset range | +8 … +24 |

Of the nine REMOVED rows, four come from a single whole section (14 55 00) being deleted. One comes from a typo repair, which reads as ADDED + REMOVED because item identity is derived from the title text.

## 4. Section-level detection

Changes are detected at **section** level, not paragraph level. If a packet reprints only part of a section, the section is still compared in full; individual paragraph-level edits inside a reprint are not isolated.

This is a deliberate design choice: section-level comparison does not require paragraph reconstruction across two PDFs, and it keeps the result deterministic and re-runnable.

## 5. Determinism

The parser canonicalises its result and hashes it. Two runs over the same file produce the same canonical SHA-256 fingerprint. On the seven real public Project Manuals, the fingerprint was identical across both runs in all seven cases. The app prints the fingerprint after every run.

## 6. What the diff does not do

- It does not detect paragraph-level edits.
- It does not infer intent: a typo fix and a genuine replacement look the same shape (ADDED + REMOVED).
- It does not decide what to do with a change — that stays with the reviewer.
- Text-based PDFs only. Scanned pages are listed as `Low-Text / Possible Scan`; there is no OCR path in the product.

## 7. Try it

- Addendum diff route: <https://specbooklog.com/addendum-diff>
- Measured benchmark page: <https://specbooklog.com/benchmarks/csi-spec-book-parser-benchmark>
- Method and `UNMEASURED` list: [BENCHMARK-METHODOLOGY.md](BENCHMARK-METHODOLOGY.md)
