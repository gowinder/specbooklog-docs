# Export shapes

SpecBookLog exports per destination, not one generic spreadsheet. Three shapes are produced, all generated in the browser tab.

| Shape | Columns | Format | Status |
|---|---|---|---|
| Procore | 21 | `.xlsx` | Official 21-column import template order |
| Autodesk Build | 10 | CSV | Prepared for import review |
| Clean Excel | 8 | CSV | No merged cells, plain header row |

Exports are available on the paid licence for the whole book. The free tier produces a watermarked `[PREVIEW]` CSV of the visible rows only.

## 1. Procore: official 21-column `.xlsx`

The paid export writes a workbook that mirrors Procore's official 21-column submittal import template:

- **Sheet name:** `Submittals`.
- **Columns:** 21, in the same order as the official template.
- **Identifier column:** formatted as text (`number_format = '@'`), so leading zeros survive. Verified on the CA DGS sample: 75 of 75 rows kept the `@` format, 75 data rows written.
- **Watermark residue:** 0. No `[PREVIEW]` marker appears anywhere in a paid export.
- **`Submittal Status` column:** written empty on purpose. Status is a workflow decision for the receiving team, not something a parser should invent.

Verified with `openpyxl` against the CA DGS master spec sample (255 pages). Column order was compared column by column against the official template.

What this is not: it is not a guarantee that a particular Procore instance will accept a particular workbook without review, and it is not a Procore partnership or certification.

## 2. Autodesk Build: 10-column CSV, prepared for import review

- **Columns:** 10.
- **Format:** CSV, generated in the tab.
- **Claim:** the file is **prepared for import review**. It is shaped for the review step, not certified for a mapping-free import.

What this is not:

- It is **not** an Autodesk certification and there is no Autodesk partnership.
- It does **not** promise that the file imports without column mapping in your project's template.
- It has **not** been validated against every Autodesk Build account configuration. Layout differences beyond the measured setup are **UNMEASURED**.

## 3. Clean Excel: 8-column CSV

- **Columns:** 8.
- **Format:** CSV with a single plain header row, no merged cells, no decorative formatting, no watermark on the paid export.
- Intended for teams that keep their own master log and want a neutral file instead of a vendor-specific template.

## 4. Source references

Every exported row carries its source reference in a compact form:

```
[p.42 · 1.5.E]
```

That is the PDF page and the CSI paragraph identifier the row was read from, so a reviewer can jump back to the clause instead of re-reading the book. The same reference is visible in the on-screen log and in the watermarked preview CSV.

## 5. Free tier exports

The free tier exports a CSV of the currently visible rows only (any 1–2 divisions, minimum 15 items, hard-capped at 25), watermarked `[PREVIEW]`. The Procore `.xlsx`, the Autodesk Build CSV and the clean Excel CSV for the whole book are part of the `$69` one-time licence. No subscription, no per-seat fees.

## 6. Related

- Benchmark numbers and method: [BENCHMARK-METHODOLOGY.md](BENCHMARK-METHODOLOGY.md)
- Import guide for both destinations: <https://specbooklog.com/guides/procore-autodesk-build-submittal-import>
- Pricing and what each tier includes: <https://specbooklog.com/pricing>
