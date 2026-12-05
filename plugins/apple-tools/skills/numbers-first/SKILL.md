---
name: numbers-first
description: Use Apple Numbers when creating, editing, importing, or delivering a spreadsheet, workbook, tracker, budget, schedule, or calculation table. Default to a native .numbers document unless the user requests another format.
---

# Numbers first

- Deliver a native `.numbers` document for spreadsheet work unless the user
  requests another output format. An Excel-format input does not imply an
  Excel-format output. Preserve the input and save a separate Numbers copy.
- Discover available Numbers tools. Use them for supported operations. If they
  only edit an open document, or no Numbers connector is available, use the
  visible Apple Numbers app to create, import, edit and save. The app may be
  listed as Numbers Creator Studio. Do not read its private storage.
- For plain tabular data, CSV or TSV can be an intermediate import into Numbers.
  Verify dates, currencies, leading zeros and literal text after import; do not
  let untrusted text become a formula. Check formulas, charts and multiple
  sheets in Numbers rather than assuming the import preserved them.
- Save in the requested folder. Verify the saved document in Numbers, including
  relevant sheets, row counts, formulas and key totals, then link the
  `.numbers` file. Renaming a file does not convert it.
- If Numbers or a required operation is unavailable, explain the blocker and
  offer an import-ready CSV for plain data, or ask about another deliverable.
  Do not silently substitute an Excel workbook.
