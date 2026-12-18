# 3mthBankStatementAnalyser

A simple, client-side web app for analyzing **PDF bank statements** (3 monthly statements) to estimate average monthly income, spend, and net cashflow.

## What it does

- Upload exactly **3 PDF bank statements** (one per month). Each PDF must contain readable text (a text layer); scanned/image-only PDFs must be OCR'd beforehand.
- Extracts transaction lines from PDFs in the browser (using PDF.js).
- Classifies transactions as **Income** or **Expense** (keyword + balance-delta heuristic).
- Marks transactions as **Recurring** or **Once-off** (based on repeated descriptions).
- Shows:
  - Average monthly income
  - Average monthly spend
  - Average net cashflow (income minus spend)
- Visualizes totals by first-word description groups (income and spend bar charts).
- Lets you manually correct results:
  - Toggle a transaction category (Income/Expense)
  - Exclude/include transactions from calculations
  - View excluded income/spend in separate lists with totals
- Sortable tables (date, description, amount, type).

## How to use

1. Open `index.html` in a browser (or serve the folder with a simple static web server).
2. Select or drag & drop exactly 3 PDF bank statements. Only `.pdf` files are accepted, and each must have readable text (OCR scanned statements first).
3. Click **Analyze Statements**.
4. Review the results and adjust as needed:
   - Click the **Income/Expense** badge to switch category.
   - Use **Exclude** to remove an item from calculations.
   - Use **Restore** to bring excluded items back.

If parsing fails, the app shows sample extracted lines to help diagnose the PDF format.

## Statement format and parser assumptions

The analyzer is **heuristic** and tuned for **text-based PDF bank statements** with a transaction table layout similar to the example below. It does not use OCR and does not understand every bank/layout.

### Example statement layout

![Example bank statement layout showing transaction number, date, description, fees, amount, and balance columns](assets/statement-example.png)

### PDF/text extraction assumptions

- PDFs must contain selectable/extractable text (scanned/image-only PDFs will not parse correctly).
- Text is read from PDF text items and grouped into lines by vertical position (with a small baseline tolerance so slightly misaligned items stay on one line), then joined left-to-right.
- Runs of spaces are collapsed before parsing, including multiple spaces inside a description.
- A transaction row that the PDF splits across two text lines (a description-only line followed by its amounts, or amounts alone on their own line) is re-joined before parsing.
- A leading numeric transaction/list number (e.g. `000123`) may appear before the date and is stripped.

### Expected transaction line shape

A line is treated as a transaction only when it matches this general shape:

```text
[optional tran no]  DD/MM/YYYY  DESCRIPTION  [optional fee/other amount columns]  AMOUNT  BALANCE
```

The parser assumes:
- The line starts with a **date** (after optional leading transaction number).
- The line contains at least **2 money values**.
- The **second-to-last** money value is the **transaction amount**.
- The **last** money value is the **running balance**.
- Everything between the date and the money values is treated as the **description** (fee columns, if present, are not parsed separately).

Lines that do not match these assumptions are skipped.

### Supported date formats

- `DD/MM/YYYY`, `DD-MM-YYYY`, `DD.MM.YYYY`
- 2-digit years are accepted (`YY` -> `19YY` for `70-99`, otherwise `20YY`)
- `YYYY/MM/DD` (or `-` / `.`) is also accepted

### Supported amount formats

Examples the parser recognizes:
- `R1,234.56`
- `-123.45`
- `R 250.00`
- `123.45*` (trailing `*` is ignored)
- Percentages such as `3,05%` or `3.05%` are **not** treated as money values

### Lines intentionally ignored

- Lines without a recognizable date
- Lines with fewer than 2 money values
- Lines with no usable description after cleanup
- Near-zero transaction amounts
- Lines whose description contains `credit rate`

### Classification assumptions (Income vs Expense)

Classification is best-effort and should be reviewed manually:

1. **Keyword rule (first):** if the description contains income-like keywords (e.g. `credit`, `deposit`, `salary`, `pension`, `interest`, `refund`, `transfer in`, `cashback`, `dividend`), it is marked as **Income**.
2. **Balance-delta rule (fallback):** if no keyword matches and a previous balance is available, the parser compares current vs previous balance:
   - balance increased => **Income**
   - balance decreased or unchanged => **Expense**
3. **Default:** if neither rule can decide, it defaults to **Expense**.

The transaction sign is normalized after classification (`Income` = positive, `Expense` = negative).

### Recurring / once-off assumptions

- Descriptions are normalized for grouping (spacing/case normalized; digits removed).
- A transaction is marked **Recurring** if the same normalized description appears **2 or more times** across all uploaded statements; otherwise **Once-off**.

### Averages and charts

- Averages are calculated as totals divided by **3 months** (the app expects 3 monthly statements).
- Charts group active transactions by the **first word** of the description (if the first token is numeric, the second word is included).
- Each chart has a **Show top** slider (1-100%) with +/- step buttons for fine control; it keeps the largest groups until their combined value reaches the selected share of the chart total, hiding small-value groups for a clearer view.

## Notes / limitations

- Runs entirely in the browser (no server-side processing).
- Designed for text-based statement layouts similar to the example above; parsing/classification is heuristic and may not be perfect for every statement.
- PDFs must contain a readable text layer. Scanned/image-only PDFs cannot be parsed unless they have been OCR'd beforehand; the app will report a file with no readable text.
- PDF text extraction depends on the PDF structure/quality.
- The app currently uses CDN-hosted libraries (PDF.js and Tailwind CSS), so an internet connection is required unless you vendor them locally.
- Always review the parsed results before using them for financial submissions.

## Tech

- Single-file app: `index.html`
- [PDF.js](https://mozilla.github.io/pdf.js/) for PDF text extraction
- [Tailwind CSS](https://tailwindcss.com/) (CDN) for styling

## Privacy

Statement PDFs are processed locally in your browser. No upload to a backend is performed by this app (aside from loading CDN assets).
