# Indus Entry Works — Production Data Entry

A single-file web app (`index.html`) for entering and managing the seven production registers
from the master workbook **Indus Entry Works_Working.xlsx**:

| Register | Rows imported | What it holds |
|---|---|---|
| Printing | 2,345 | Machine, code, type, size, GSM, impression, paper part, print sides, quantity, weight |
| Paper Sheet | 733 | Code, content, mill, size, GSM, reams, sheets, actual sheets, weight |
| Lamination | 936 | Machine, code, content, qty |
| Folding | 1,624 | Machine, code, content, form no., qty, entry mark |
| Mix Cover Data | 140 | Book code, required, printed, pending, double identification, status |
| Stock Data | 12 | Code, content, stock, status |
| Remarks | 74 | Code, remarks, entry status |

All 5,864 rows are imported exactly as they appear in the workbook — same values, same dates,
same text. **Your original sheet is never modified.** The app keeps its own copy in the browser
and can sync to a brand-new Google Sheet.


## Book names (live from Mudran Orders)

Every entry form shows the **book name in a banner at the top centre** as soon as you type the
book code. Names come from the **All Book Data** tab of the *Mudran Orders* sheet
(column A = Book Code, column B = Book Name, ~2,500 codes) and are read live through the Google
Sheets API, then cached in the browser so they still appear offline.

- A **Book Name** column sits right after the code in all seven registers, in the CSV export and
  in the synced Google Sheet. You can search by book name as well as by code.
- Codes holding several books (`2023, 1356, 1400`) show all their names joined with ` · `.
- Codes with no match show a dash and a note; the sheet ID and tab name are editable in
  **Settings → Book names**.

## Printing auto-fill from the Paper Sheet

While entering a Printing row, changing **Code** or **Type** pulls the latest matching Paper Sheet
row (same code + same content) and fills:

| Printing field | Taken from Paper Sheet |
|---|---|
| Length (m) | Length ÷ 1000 |
| Width (m) | Width ÷ 1000 |
| GSM | GSM |
| Paper Part | *Part*, only when that paper row holds a real number |

The paper sheet's *Part* column is a date in most rows (`2026-01-02`) and `-` in others, so Paper
Part stays manual in those cases — a date is never written into a number field. A note under the
form shows which paper row was used, or that none was found.

## Publish it on GitHub Pages

1. Open the repo `mudran-orders` → **Add file → Upload files**.
2. Drop in `index.html` (it replaces the empty one) and commit.
3. Pages is already enabled on `main` / root, so the app goes live at
   `https://akashbtt2-boop.github.io/mudran-orders/` within a minute.

You can also just double-click `index.html` — it runs offline straight from disk.

## Features

- **Data entry forms** for all seven registers, with required-field checks and dropdown
  suggestions built from the values already in your data.
- **Automatic calculations** (verified against every row of the workbook — 0 mismatches):
  - Printing — `Quantity = Impression ÷ (Paper Part × Print Sides)`,
    `Weight (KG) = Quantity × Length(m) × Width(m) × GSM ÷ 1000`
  - Paper Sheet — `Actual Sheets = Ream × 500 + QTY(Sheet)`,
    `Weight = Actual Sheets × (Length÷1000) × (Width÷1000) × GSM ÷ 1000`
  - Mix Cover — `Pending = Required − printed qty of that entry group`, plus an automatic
    Completed / Pending status suggestion
  - Stock — `Consumed = Σ printing quantity for that code` inside a chosen window,
    `Balance = Stock − Consumed`
- **Search, filters, sorting and paging** on every register (free text, machine / type /
  operator / mill facets, date range, 25–200 rows per page).
- **Dashboard** — printed weight, impressions, paper issued, cover pending, monthly trend,
  machine split, stock balance, a data-health check and a recent-entries feed.
- **Edit / delete** any row, with Undo after deleting.
- **Google Sheets sync** — sign in once, create a fresh spreadsheet, and new entries are
  appended automatically (or push / pull everything on demand).
- **Backup** — export JSON (full restore) or per-register CSV that opens in Excel.
- Offline-first: data lives in the browser under the key `iew.db.v1`.

## Google Sheets sync setup (one time, ~5 minutes)

1. Open [console.cloud.google.com](https://console.cloud.google.com) and create a project.
2. **APIs & Services → Library** → enable **Google Sheets API**.
3. **OAuth consent screen** → External → add your own Google account as a test user.
4. **Credentials → Create credentials → OAuth client ID → Web application**.
5. Under **Authorised JavaScript origins** add `https://akashbtt2-boop.github.io`
   (and `http://localhost:8000` if you test locally).
6. In the app open **Settings & Sync**, paste the client ID, then press
   **Sign in & create new sheet**. A spreadsheet named *Indus Entry Works — Production Data*
   is created in your Drive with all seven tabs filled from this app.
