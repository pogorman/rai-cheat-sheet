# Project: RAI Cheat Sheet

## Overview
Single-page HTML reference synthesizing 5 Microsoft Responsible AI documents into a sales enablement tool for Copilot Studio agent engagements.

## Key Files
- `rai-cheat-sheet.html` — the deliverable; self-contained, no build step
- `source-docs/` — input PDFs and Excel (not committed to git)

## Conventions
- This is a static content project — no build tools, no runtime
- Source docs are local-only; do not commit them to git
- The HTML file uses inline CSS with Fluent Design colors
- Content is written for a Microsoft technical seller audience

## When Updating the Cheat Sheet
- Edit `rai-cheat-sheet.html` directly
- Keep the Fluent Design styling consistent (CSS vars are at the top of the file)
- Maintain the top-to-bottom conversation flow: context → talking points → details → objections
- Collapsible sections use native `<details>` elements
