# How I Was Built

A plain-language walkthrough of how this cheat sheet was created.

## Step 1: Gather the source documents

Five Microsoft Responsible AI documents were placed in the `source-docs/` folder:
- RAI Standard v2 (PDF) — the enforceable requirements
- RAI Impact Assessment Template (PDF) — the per-system assessment process
- Frontier Governance Framework (PDF) — frontier model risk management
- RAI Maturity Model whitepaper (PDF) — organizational maturity framework
- HAX Workbook (Excel) — human-AI interaction design guidelines

## Step 2: Extract text from all documents

PDFs were extracted using Python's PyPDF2 library (the built-in PDF reader tool wasn't available on Windows). The Excel workbook was read with openpyxl. All five documents were processed in parallel.

**Gotcha:** Windows default encoding (cp1252) choked on Unicode characters in the Maturity Model PDF. Fixed by adding `sys.stdout.reconfigure(encoding='utf-8')`.

## Step 3: Synthesize into a seller-focused summary

All extracted content was analyzed with a focus on:
- What a Microsoft technical seller needs to know when positioning Copilot Studio agents
- Key talking points for customer conversations
- Design requirements that must be addressed in every agent engagement
- Common objections and how to handle them

## Step 4: Create the HTML cheat sheet

The summary was turned into a single-file HTML page (`rai-cheat-sheet.html`) with:
- Fluent Design–inspired styling (Segoe UI, Microsoft blue palette)
- Collapsible `<details>` sections for depth without clutter
- Responsive layout for mobile and print
- No external dependencies — works offline

## Step 5: Push to GitHub

A new repo (`pogorman/rai-cheat-sheet`) was created via `gh repo create`. Only the HTML file was committed — source docs were excluded to avoid redistributing Microsoft documents.
