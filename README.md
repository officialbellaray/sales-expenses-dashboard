# Excel Live Dashboard (Sales and Expenses Tracker)

A browser-based dashboard that turns an Excel or CSV file of sales and expenses into live totals, charts and a searchable table. Built with plain HTML, CSS and JavaScript, [Chart.js](https://www.chartjs.org/) for charts and [SheetJS](https://sheetjs.com/) to read Excel files. No build step and no database.

![Dashboard](screenshots/dashboard.png)

## Features

- **4 live KPIs:** total sales, total expense, profit (sales minus expense) and average sale per record.
- **3 charts:** sales by month, sales by region (doughnut) and product performance.
- **3 ways to get data in:** upload an `.xlsx`, `.xls` or `.csv` file; add a record with the 6-field form; or load the built-in sample.
- **Search and filter:** free-text search plus a region filter over the records table, with a profit column for every row.
- **Export:** download all records as `dashboard-data.csv`, which opens in Excel.
- **Flexible column names:** each field accepts alternative headers (for example `Revenue` or `Amount` for Sales, `Cost` or `Spend` for Expense).
- **Saved in the browser:** records persist between visits through `localStorage`; nothing is uploaded to a server.

## Expected columns

| Date | Product | Region | Sales | Expense | Status |
|---|---|---|---|---|---|
| 2026-01-05 | Rice | Lagos | 520000 | 350000 | Paid |

Extra columns are ignored. A sample file is in `data/sample-dashboard-data.csv`.

## Run it

Option 1: open `index.html` in a browser.

Option 2: use the small Node.js server (no packages to install):

```bash
node server.mjs
# Dashboard running at http://localhost:4173
```

The page loads Chart.js and SheetJS from a CDN, so it needs an internet connection the first time.

## Date handling fix

The first version converted dates with `toISOString()`, which converts to UTC first. In time zones ahead of UTC, such as Nigeria (UTC+1), every text or Excel date moved back one day, so a sale on 1 March was counted in February. This version reads dates as local calendar days and reads Excel date cells as day numbers. It was checked in a real browser in four time zones (UTC, Africa/Lagos, America/New_York, Asia/Tokyo) with a file whose dates fall on month boundaries.

## Known limitations

- Totals include every status. Rows marked `Cancelled` or `Pending` are counted in sales, expense and profit, so filter or remove them first if you want paid sales only.
- Status and product text is shown as typed, so `pending` and `Pending`, or `oil` and `Palm Oil`, count as different values.
- A date that cannot be read is silently replaced by today's date.
- Data lives in one browser. There is no login, no multi-user sharing and no cloud storage yet.

## Roadmap

A cloud version would keep the Excel file in OneDrive or SharePoint and read it through the Microsoft Graph API, so the dashboard updates without re-uploading.

## Tools
HTML, CSS, JavaScript, Chart.js, SheetJS, Node.js, Excel.

*Author: Bella Glory Ugochukwu*
