# 3mthBankStatementAnalyser

A simple, client-side web app for analyzing **Nedbank PDF bank statements** (designed for ~3 months of statements) to estimate average monthly income, spend, and net cashflow.

## What it does

- Upload one or more PDF bank statements (3 monthly statements recommended).
- Extracts transaction lines from PDFs in the browser (using PDF.js).
- Classifies transactions as **Income** or **Expense** (keyword + balance-delta heuristic).
- Marks transactions as **Recurring** or **Once-off** (based on repeated descriptions).
- Shows:
  - Average monthly income
  - Average monthly spend
  - Average net cashflow (income minus spend)
- Lets you manually correct results:
  - Toggle a transaction category (Income/Expense)
  - Exclude/include transactions from calculations
  - View excluded income/spend in separate lists with totals
- Sortable tables (date, description, amount, type).

## How to use

1. Open `index.html` in a browser (or serve the folder with a simple static web server).
2. Select/drop your PDF bank statements.
3. Click **Analyze Statements**.
4. Review the results and adjust:
   - Click the **Income/Expense** badge to switch category.
   - Use **Exclude** to remove an item from calculations.
   - Use **Restore** to bring excluded items back.

## Notes / limitations

- Runs entirely in the browser (no server-side processing).
- Parsing/classification is heuristic and may not be perfect for every statement layout; manual review is expected.
- PDF text extraction depends on the PDF structure/quality.
- The app currently uses CDN-hosted libraries (PDF.js and Tailwind CSS), so an internet connection is required unless you vendor them locally.

## Tech

- Single-file app: `index.html`
- [PDF.js](https://mozilla.github.io/pdf.js/) for PDF text extraction
- [Tailwind CSS](https://tailwindcss.com/) (CDN) for styling

## Privacy

Statement PDFs are processed locally in your browser. No upload to a backend is performed by this app (aside from loading CDN assets).
