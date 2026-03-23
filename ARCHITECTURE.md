# Architecture

This is a static content project — no build tools, no runtime, no dependencies.

## Structure

```
rai/
├── rai-cheat-sheet.html    # Output: self-contained HTML reference (no external deps)
├── source-docs/            # Input: Microsoft RAI source documents
│   ├── Microsoft-Responsible-AI-Standard-General-Requirements.pdf
│   ├── Microsoft-RAI-Impact-Assessment-Template.pdf
│   ├── Microsoft-Frontier-Governance-Framework.pdf
│   ├── RAI_Maturity_Model_Aether_Microsoft_whitepaper.pdf
│   └── 2-HAX_Workbook.xlsx
├── README.md
├── ARCHITECTURE.md
├── FAQ.md
├── USER-GUIDE.md
├── HOW-I-WAS-BUILT.md
└── CLAUDE.md
```

## Design Decisions

- **Single-file HTML** — no build step, no framework, no CDN. Drop it in a browser and it works. Inline CSS with Fluent Design–inspired colors.
- **Source docs not committed** — only the cheat sheet HTML is in version control. Source PDFs are local-only to avoid redistributing Microsoft internal documents.
- **Collapsible sections** — uses native `<details>` elements so the page stays scannable but full detail is one click away.
