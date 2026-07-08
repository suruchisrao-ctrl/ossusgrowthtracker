# Ossus Growth Tracker — Setup

A branded investor dashboard for six growth markers, hosted free on **GitHub Pages**, with a **Google Sheet** as the read/write backend (via a small Google Apps Script Web App).

The site works out of the box on **demo data**. Do the two setup blocks below to make it live.

---

## Files
| File | What it is |
|---|---|
| `index.html` | The dashboard. The only file GitHub Pages needs. |
| `Code.gs` | Backend code you paste into Google Apps Script. |
| `SETUP.md` | This guide. |

---

## Part 1 — The Google Sheet backend (read + write)

1. Create a new Google Sheet (any name). This holds your data.
2. In the menu: **Extensions → Apps Script**.
3. Delete whatever is in `Code.gs`, paste the entire contents of the provided **`Code.gs`**, and **Save**.
4. Run the function `getSheet_` once (select it in the toolbar dropdown → **Run**). Approve the permissions prompt. This creates a tab called **`Tracker`** with the six markers and the month columns, pre-filled with zeros.
5. Deploy it as a Web App:
   - **Deploy → New deployment → (gear) Web app**.
   - **Description:** anything. **Execute as:** *Me*. **Who has access:** *Anyone*.
   - Click **Deploy**, approve, and **copy the Web app URL** (ends in `/exec`).

> Security note: "Anyone" means anyone with the URL can read and write the six numbers. That's normal for a lightweight dashboard, but the URL is effectively the password — don't post it publicly. If you need it locked down, tell me and I'll add a shared-secret token to both files.

## Part 2 — Point the site at your Sheet

Open **`index.html`** and edit the two lines near the top of the `<script>` (search for `CONFIG`):

```js
const API_URL    = 'PASTE_YOUR_APPS_SCRIPT_WEBAPP_URL_HERE';  // the /exec URL from step 5
const SHEET_MODE = 'demo';   // change to 'live'
```

Set `API_URL` to your `/exec` URL and change `SHEET_MODE` to `'live'`. Save.

## Part 3 — Host on GitHub Pages

1. Create a new GitHub repository (e.g. `growth-tracker`).
2. Upload **`index.html`** (and optionally `SETUP.md`, `Code.gs`) to the repo root.
3. **Settings → Pages → Build and deployment → Source: Deploy from a branch**, branch **`main`**, folder **`/ (root)`**, **Save**.
4. Wait ~1 minute. Your dashboard is live at `https://<username>.github.io/growth-tracker/`.

Done. Edit numbers in the table → **Save to Google Sheet**. Or edit the Sheet directly and hit **Reload from Sheet**.

---

## The six markers (from your notes)
1. **H₂ production cost (₹/kg)** — production cost per kilo; falling is the win.
2. **New customer conversions / mo** — plus an auto-calculated **cumulative accounts** line.
3. **New geographies** — cumulative regions with an active site/contract.
4. **Investor conversations** — cumulative active dialogues.
5. **Team size** — headcount at month end.
6. **Prizes / awards** — cumulative recognitions.

Timeline runs **Mar-2026 → Mar-2027**; months after Jul-2026 render as projections (amber). The seed numbers are illustrative placeholders — replace with your real figures.

## Changing months / markers later
The month list and marker names are defined in **both** `index.html` (`MONTHS`, `MARKERS`) and `Code.gs` (`MONTHS`, `MARKER_ORDER`). Keep them identical if you edit them. After changing `Code.gs`, redeploy: **Deploy → Manage deployments → edit → New version**.

## Troubleshooting
- **"Couldn't reach Sheet — showing demo data"**: `API_URL` wrong, or deployment access isn't *Anyone*, or you didn't redeploy after editing `Code.gs`.
- **Saves silently fail**: re-check *Who has access: Anyone* and that you copied the `/exec` (not `/dev`) URL.
- **CORS errors in console**: make sure `SHEET_MODE` is `'live'` and the URL is the `/exec` deployment URL.

---

## v2 update — Benchmarks & Customers now in the Sheet

The backend (`Code.gs`) now manages **three tabs**, all auto-created on first run when you run `getSheet_`… actually just run **any** function once (e.g. `readCust_`) to create them, or they build themselves on the first web request:

| Tab | What it holds | Edited from |
|---|---|---|
| `Tracker` | The six growth markers × 13 months | Growth dashboard (`index.html`) or the Sheet |
| `Benchmarks` | Parity costs (₹/kg-H₂-eq) + notes for the four alternatives | Parity page (`parity.html`) or the Sheet |
| `Customers` | Roster: name, sector, first-commission, Old/New, peak revenue, monthly revenue ramp | The Sheet (dashboard reads it) |

### Parity page (`parity.html`)
Set the **same** `API_URL` and `SHEET_MODE='live'` as `index.html`. When live, it reads the `Benchmarks` tab on load, and you can **click any benchmark cost in the parity table to edit it** — the change saves straight back to the Sheet. If the Sheet is unreachable it silently falls back to the in-file defaults.

### Customers (old vs new)
The dashboard's **Customers** section reads the `Customers` tab. It's seeded from your Series A model: **SAYAJI** is the one "Old" anchor account (live Apr-2026); the other nine (ONGC, ETERNIS, TSK, THERMAX CBG, HINDALCO, MRPL, BIAL CBG, JSW, UNILEVER) are "New", first commissioning Sep-2026 onward. Peak revenue and the monthly ramp come from each account's phase build-up. Edit names, status, or the revenue ramp directly in the Sheet and hit **Reload from Sheet**.

> To add a customer: add a row to the `Customers` tab (fill `Status` = Old/New and the month columns), then reload. To add a benchmark: add a row to `Benchmarks`; also add a matching entry with a colour to the `BENCH` array in `parity.html`.

### After editing `Code.gs`
Always redeploy: **Deploy → Manage deployments → edit (pencil) → Version: New version → Deploy**. Existing URL stays the same.

---

## v3 update — Investors, Prizes, People, and ₹-lakhs revenue

The backend now manages **five tabs** (all auto-created). Two are new, and a few markers changed.

### New tabs
| Tab | Columns |
|---|---|
| `Investors` | Investor · Term sheet? (Yes/No/In progress) · Last valuation (Cr) · First contact · Notes |
| `Prizes` | Prize · For what · Month · Amount (₹ lakhs) |

Both start with clearly-labelled **placeholder rows** — edit them in the Sheet and hit **Reload from Sheet**. The dashboard shows an Investor-pipeline table (with term-sheet badges and top valuation) and a Prizes & awards table.

### Marker changes in the `Tracker` tab
- **People**: the single “Team size” row was replaced by **`People added`** and **`People lost`** (per month). The dashboard's People chart shows net change — added bars up, lost bars down — with headcount as a running line. **Headcount is now derived** (running total of added − lost); you no longer type it directly.
- **Recognition**: the “Prizes / awards” count became **`Prize money (INR lakhs)`**. This row is auto-filled from the `Prizes` tab (summing each month's amounts), so the chart and the prize table always agree — edit prizes in the `Prizes` tab, not this row.

### Revenue is now ₹ lakhs / month
The `Customers` tab's month columns now hold **monthly revenue in ₹ lakhs** (not cumulative ₹Cr). On first build they're seeded with a run-rate (peak annual ÷ 12) from each account's commissioning month; **replace them with your real monthly figures** in the Sheet. The dashboard's Revenue-ramp chart plots the monthly total in ₹L.

> After replacing `Code.gs` with v3, redeploy (**Deploy → Manage deployments → edit → New version**). If you already had v2 tabs, the new `Investors`/`Prizes` tabs are created automatically; the `Tracker` tab keeps its old rows, so delete the old “Team size” and “Prizes / awards” rows and add `People added`, `People lost`, `Prize money (INR lakhs)` (or just rename them) to match.
