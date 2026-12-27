# 2026 IRS Split-Rate Mileage & Tax Set-Aside Calculator

![2026 Split-Rate Mileage & Tax Calculator](assets/cover.png)

A free mileage log and quarterly tax set-aside estimator for US freelancers, rideshare and delivery drivers, 1099 contractors, and solo business owners.

The IRS standard business mileage rate **changed mid-year in 2026**:

| Period | 2026 IRS business rate |
| --- | --- |
| Jan 1 to Jun 30, 2026 (H1) | **72.5 cents / mile** |
| Jul 1 to Dec 31, 2026 (H2) | **76.0 cents / mile** |

Most flat-rate spreadsheets apply one rate to the whole year, so the 2026 total comes out wrong. Both tools here pick the rate from each trip's date.

![Offline calculator with sample trips](assets/screenshot.png)

## What's inside

| File | What it is |
| --- | --- |
| [`mileage-tax-calculator.html`](mileage-tax-calculator.html) | Single-file offline calculator. Double-click to open in any browser. No install, no account, no internet needed. Saves trips in your browser and exports CSV. |
| [`2026-Mileage-and-Tax-Set-Aside.xlsx`](2026-Mileage-and-Tax-Set-Aside.xlsx) | Two-tab workbook for Excel, Google Sheets, or LibreOffice Calc: a split-rate mileage log and a Q1 to Q4 tax set-aside estimator. |

## Quick start: offline HTML calculator

1. Download this repo (**Code > Download ZIP**) and unzip it.
2. Double-click `mileage-tax-calculator.html`.
3. Click **Load Sample** to see how the split works, then **Clear**.
4. Enter each trip's date, purpose, and business miles, then click **+ Add Trip**. The H1/H2 period, rate, and deduction fill in automatically.
5. In section 2, enter your 2026 gross income, other business expenses, and a set-aside percentage (default 28%) to estimate what to set aside before the **Jan 15, 2027** Q4 estimated tax deadline.
6. Click **Export CSV** to save your log.

## Quick start: Excel / Google Sheets workbook

1. Open `2026-Mileage-and-Tax-Set-Aside.xlsx` in Excel or LibreOffice, or upload it to Google Drive and open it with Google Sheets.
2. On **01_Mileage_Log_2026**, overwrite the 4 sample rows with your own trips (rows 10 to 209 are ready with formulas). Period, rate, deduction, and quarter calculate automatically.
3. On **02_Quarterly_Tax_Estimator**, enter quarterly gross income and expenses in the blue input cells. Mileage deductions pull in from the log by quarter, and the sheet estimates net profit and tax set-aside for each quarter.
4. Both rates live in cells `B4` and `B5` of the mileage tab, so you can adjust them if the IRS updates the rate.

With the sample trips, the workbook totals 110.0 H1 miles ($79.75) and 125.0 H2 miles ($95.00), for a 2026 mileage deduction of **$174.75**.

## Privacy

Everything runs locally. The HTML calculator stores trips only in your own browser's `localStorage`, and the workbook stays on your computer or in your own Google Drive. Nothing is uploaded.

## Need more?

This free pack covers mileage and a quick quarterly estimate. If you want full year-end books:

| Tool | What it adds | Price |
| --- | --- | --- |
| [SoloBooks Local](https://jacksonomari.gumroad.com/l/solobooks-local) | 7-tab 2026 bookkeeping kit: income and Schedule C expense ledgers, overdue invoice tracker, P&L dashboard with charts, split-rate mileage, and a 1-page CPA year-end summary, plus an offline HTML companion app | $24 one-time |
| [Freelancer Freedom Bundle](https://jacksonomari.gumroad.com/l/freelancer-freedom-bundle) | SoloBooks Local plus HourBill Local (offline time tracking, Harvest/Toggl import, and PDF invoices) | $39 one-time |
| [All Micro-Tools](https://micro-tools.apps.grok.bot) | Live demos of every free and paid offline tool | Free to browse |

## Disclaimer

Record-keeping and planning tool only. **Not tax, legal, or accounting advice.** Check your figures with a licensed tax professional.

## License

[MIT](LICENSE). Free to use, modify, and share.

---

**Suggested GitHub repo description:** Free 2026 IRS split-rate mileage log and quarterly tax set-aside calculator (72.5 cents H1, 76 cents H2). Offline HTML plus Excel/Google Sheets. Not tax advice.

**Suggested GitHub topics:** `mileage-tracker` `irs-mileage-rate` `tax-calculator` `freelancer` `1099` `rideshare` `excel` `google-sheets` `offline` `local-first` `self-employed` `bookkeeping`
