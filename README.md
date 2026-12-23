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


## Dashboard

- **Date range** — From / To boxes plus All time, This month, Last month, This year presets. The
  range drives the KPI cards, the pivot, mix-cover, data health and the recent-entries feed.
  (Stock Data has no date column, so its balance card always shows the live figure.)
- **Machine × month pivot** — rows are machines, columns are months, with a switch between
  **weight in tonnes** and **impressions**, a totals row/column and a CSV export.
- **Statistics switch** (top right) — off hides every statistic and leaves only the four quick-entry
  buttons (Printing, Paper Sheet, Lamination, Folding), which is the screen an operator needs. The
  choice is remembered per user in that browser.

## Mobile / PWA

The app is now an installable Progressive Web App: `manifest.webmanifest`, `sw.js` and the two icons
must sit next to `index.html`.

- **Android/Chrome:** open the site → menu → *Install app* (or *Add to Home screen*).
- **iPhone/Safari:** Share → *Add to Home Screen*.
- It opens full-screen without the browser bar, keeps working offline (cached shell + last data),
  and updates itself when you upload a new `index.html`.

To publish it in the Play Store later, run the same site through **PWABuilder** or **Bubblewrap**
to produce a signed Android package — no rewrite needed.


## Performance pass (this version)

| What | Before | Now |
|---|---|---|
| Page download | 1.30 MB (seed data inside the page) | **148 KB** — the 1.2 MB master workbook now sits in `seed.js` and is fetched only when an admin presses *Upload starting data* |
| Repeat visit | full download again | service worker serves the shell; last data appears in ~0.4 s while the sheet is re-checked in the background |
| Saving an entry | write → refetch the whole register (≈250 KB) → re-render | write → patch that one row in place; no refetch |
| Browser storage | one 1.2 MB blob rewritten on every save | one key per register (`iew.s.printing`, …), only the changed one is written |

Deleting a row renumbers the following rows locally, so row references stay correct without a reload.

## Filters

- Every register **and** the Mudran Orders page has the **Filters** switch with a multi-select
  dropdown per column, a search box inside the dropdown, and value counts.
- Values are now listed **in ascending order** (numbers 1, 2, 3, 10, 11 — not 1, 10, 2), with
  `(empty)` last. Text sorts alphabetically, digits inside text respected.

## Theme

Warm devotional palette: cream paper background, deep maroon sidebar, saffron (bhagwa) and brick-red
accents, gold and green for status. All contrast kept for daylight readability on the factory floor.

## Files to upload

`index.html`, `seed.js`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`
(plus `Code.gs` in Apps Script). `seed.js` is only needed for the one-time upload.


## Mudran Orders speed

- **One call instead of two** — `bookOpen` returns the tab list *and* the tab data together (was
  `bookTabs` then `bookSheet`).
- **Server-side cache** — the backend caches each tab's payload in `CacheService` for 5 minutes and
  clears it whenever someone edits that tab, so repeat visits skip reading the sheet entirely.
- **Browser cache** — the last download of each tab is kept in `localStorage` (`iew.bk.<tab>`, about
  380 KB for All Book Data). Opening the page paints it instantly, then refreshes quietly.
- **Prefetch** — right after sign-in the app fetches All Book Data in the background, so the first
  time you click Mudran Orders it is already there.

Measured with a 2,500-row, 16-column master: first open ~240 ms (after prefetch), cached open ~25 ms,
tab switch ~45 ms. Backend must be **v1.6** for `bookOpen`.


## Android app (APK)

`IndusEntry.apk` is a signed, installable Android app (Android 5.0+). It is a native WebView
shell around the hosted web app, so it always shows the latest version — updating the website
updates the app, no new APK needed.

- Install: copy to the phone, tap, allow “unknown source” for the app you are installing from.
- Back button navigates inside the app; external links open in the browser.
- Signed with `indus-release.jks` (alias `indus`, password `indus2026`). **Keep that file safe** —
  every future version must be signed with it or Android will refuse to update the app.

## Security: backend connection is admin-only

- The Apps Script URL is no longer shown anywhere in the UI for normal users. The Settings page
  shows them a plain “Connection — managed” card instead.
- The URL is stored obfuscated in the bundle (base64, decoded at runtime) rather than as plain
  text, so a casual view-source does not reveal it.
- The “Backend settings” link was removed from the sign-in screen — the app is pre-connected.
- Honest limit: in any web or APK bundle a determined person can still extract the URL. The real
  protection is the login and the per-user rights enforced by the backend, not the secrecy of the
  address.

## Search

- Printing, Paper Sheet, Lamination, Folding: a dedicated **Book code** box beside the normal
  search, matching as you type and independent of it.
- Mudran Orders: separate **Book code** and **Fig code** boxes (the Fig code box appears only on
  tabs that have that column, e.g. Web Offset).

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
