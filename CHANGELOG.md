# Changelog

## Unreleased

- Link the app back to the Selimoglu studio and keep one support link, in the footer.
- Give search engines and link previews an accurate title, description and share image, describe the tool in structured data, and link the page to its guide on selimoglu.org.
- Show what the tool takes, gives back and leaves to you below the app. The text is in the page itself, so it can be read without JavaScript.
- Send visitors from the old vercel.app address to the selimoglu.org one.

## Reliability fixes — 2026-11-13

- Reject overflow numbers and excessive JSON nesting before scoring or exporting responses.
- Bound custom expected values and discard unchecked response metadata.
- Protect exported CSV cells from spreadsheet formula interpretation.
- Prevent old file reads from replacing newer parser runs or manual work.
- Add focused input-boundary and browser recovery regressions.

## 1.0.0 — 2026-11-13

- Add 36 paired English/Turkish fixtures across numbers, dates, casing, and negative commands.
- Add locale-aware reference parsers and an explicitly naive demonstration baseline.
- Add exact structured-output scoring with passed, failed, and missing results.
- Add case inspectors, manual response checks, filters, and custom in-memory cases.
- Add prompt export, validated response import, JSON/CSV reports, and a local CLI.
- Add regression tests, English documentation, local artwork, MIT licensing, and Ufodia support links.
