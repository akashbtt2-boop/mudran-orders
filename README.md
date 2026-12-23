# Indus Entry Works — multi-user production data app

Two files:

| File | What it is |
|---|---|
| `index.html` | The whole web app (single file, no build step). Publish it on GitHub Pages or open it from disk. |
| `Code.gs` | The backend. Paste it into the Apps Script editor of the Google Sheet that will hold your data. |

Users, passwords and every production row live in **your** Google Sheet. The website stores
nothing but a session token in the browser.

---

## 1. Backend setup (one time, ~10 minutes)

1. Open the Google Sheet you want to use as the database.
   Use a **new** Google-native sheet (for example the *Indus Entry Works — Production Data* sheet
   the earlier version created). Do **not** run this on your original workbook.
2. **Extensions → Apps Script**. Delete whatever is in `Code.gs` and paste the whole of `Code.gs`
   from this folder.
3. Press **Save**, choose `setup` in the function dropdown and press **Run**.
   Approve the permissions when Google asks (it needs to read and write this spreadsheet).
4. **Deploy → New deployment → type “Web app”**
   - Description: `Indus Entry Works`
   - **Execute as: Me**
   - **Who has access: Anyone**
   Press **Deploy** and copy the **Web app URL** (it ends with `/exec`).
5. Open the app, click **Backend settings** under the sign-in box, paste that URL, press **Test**
   (you should see “connected”), then **Save**.
6. Sign in with **admin / admin123**, then immediately go to **Settings → Change password**.

> Whenever you change `Code.gs`, use **Deploy → Manage deployments → Edit → Version: New version**.
> The URL stays the same.

### What `setup()` does

- Creates the seven tabs with your original headers, in your original column order.
- Removes any extra columns to the right (this is what strips the “Book Name” column the first
  version added), so the sheet matches your workbook exactly.
- Creates the `Users` tab and the first administrator (`admin` / `admin123`).

### Loading your 5,864 existing rows

Sign in as admin → **Settings → Upload starting data**. Each tab is cleared and then filled with
the master workbook rows, in the original format. Run it once.

---

## 2. Accounts and rights

- **Create account** on the sign-in screen → the account is created but **inactive** until an
  administrator approves it.
- **Users & access** (admin only) lists everyone with four switches per person:

| Switch | Effect |
|---|---|
| Approved | can sign in at all |
| Can enter | sees **New entry** on the registers |
| Can edit | sees the pencil (edit) button on each row |
| Can delete | sees the bin (delete) button on each row |

Everyone can always read the data. A person with no switches ticked gets a clean view-only app.
The admin can also add users directly, reset passwords and delete accounts. Rights are enforced
by the backend as well, so hiding a button is not the only protection.

Passwords are stored as a salted SHA-256 hash — never in plain text.

---

## 3. Sheet format — unchanged

Rows are written into these tabs with exactly these columns, in this order:

| Tab | Columns |
|---|---|
| Printing | Date, Machine, Code, Type, Length, Width, GSM, Impression, Paper Part, Print Sides, Quantity, Weight (KG), Remarks, Operator |
| Paper Sheet | Date, Code, Content, Mill, Length, Width, GSM, QTY (Ream), QTY(Sheet), Part, Actual Sheets, Papper Issue, Partial Issued, Weight |
| Lamination | Date, Machine, Code, Content, QTY, Remarks, Operator |
| Folding | Date, Machine, Code, Content, Form No., QTY, Entry Mark, Operators |
| Mix Cover Data | Date, Book Code, Required, Printed, Pending, Double Identification, Status |
| Stock Data | Code, Content, Stock, Status |
| Remarks | Code, Remarks, Entry Status |

No extra columns are ever added. Book names are shown **inside the app only**.

---

## 4. Automation

- **Printing** — `Quantity = Impression ÷ (Paper Part × Print Sides)`,
  `Weight (KG) = Quantity × Length(m) × Width(m) × GSM ÷ 1000`
- **Paper Sheet** — `Actual Sheets = QTY(Ream) × 500 + QTY(Sheet)`,
  `Weight = Actual Sheets × (Length÷1000) × (Width÷1000) × GSM ÷ 1000`
- **Mix Cover** — `Pending = Required − printed qty of that entry group`, status auto-suggested
- **Stock** — `Consumed = Σ printing quantity for that code` in the chosen window,
  `Balance = Stock − Consumed`
- **Printing auto-fill** — typing Code + Type pulls Length ÷ 1000, Width ÷ 1000 and GSM from the
  latest Paper Sheet row with the same code and content. Paper Part is filled only when that paper
  row carries a real number (the column holds dates in most rows, so it stays manual otherwise).
- **Book names** — shown in a banner at the top of every entry form and as a Book Name column in
  the registers, read from the **All Book Data** tab of the Mudran Orders sheet through the
  backend, cached for 6 hours.

---


## New in this version

**Per-user right for the sensitive registers.** Remarks and Mix Cover Data are now hidden from the
sidebar for anyone without the **Remarks & Mix Cover** switch in *Users & access*. Admins always
see them; opening the URL directly bounces a normal user back to the dashboard.

**Filter panel.** The **Filters** switch at the top right of every register adds a filter row under
the header with a dropdown for **every column** (including Book Name). Each dropdown lists the
values present with their counts, supports search and multi-select, and the table, pager and CSV
export all follow the selection.

**Mudran Orders page.** A new sidebar page shows the Mudran Orders sheet itself — All Book Data,
Komori, Web Offset and Completed — with search, paging and a 60-second auto-refresh. Users with
**Can edit** can change any cell; the change is written straight into that sheet.

**Connection test** now uses the same call path as sign-in, so a green *connected* really means the
app can log in, and it prints the exact URL it tried when it fails.

## 5. Publishing

Upload `index.html` to a GitHub Pages repository (for example `mudran-orders`), or open it locally.
Because everything goes through the Apps Script URL, the site itself needs no server.

## 6. Troubleshooting

| Symptom | Fix |
|---|---|
| “Could not reach the backend URL” | Check the URL ends in `/exec`, and that the deployment is **Anyone** access. |
| “Please sign in again” right after signing in | The session expires after 12 hours, or the script was redeployed — sign in again. |
| Changes in the sheet do not appear | Press **Settings → Reload data** (the app caches the last download). |
| “Waiting for administrator approval” | The admin must switch **Approved** on in *Users & access*. |
| Login works but the sheet is empty | Admin: **Settings → Upload starting data**. |

**Security note:** this is a shared-password system for an internal factory tool, not bank-grade
security. Use real passwords, keep the Web App URL among your staff, and give delete rights only
to people who need them. Apps Script also has daily quota limits (far above normal data entry).
