<<<<<<< HEAD
# THREADLY clothing inventory

QR-based clothing inventory and sales tracker. The dashboard opens directly; Express serves the frontend and handles inventory, QR codes, and sales using the existing Supabase tables.

## Run locally on Windows

Use Node.js 22 or newer. From PowerShell:

```powershell
cd "C:\Users\matta\OneDrive\Documents\ChatGPT\OS&CN\qr-clothing-inventory"
node --version
Copy-Item .env.example .env
notepad .env
npm install
npm start
```

In `.env`, replace the example values for `SUPABASE_URL` and `SUPABASE_SECRET_KEY`. Keep the Supabase secret key in this server-side `.env` file only; do not put it in frontend code or commit `.env`. Manager username, password, and session settings are no longer used.

`PUBLIC_APP_URL` is already set for local use. If you scan a generated QR code with a phone on the same Wi-Fi, change it to `http://<your-computer-LAN-IP>:3000` (find the IPv4 address with `ipconfig`) and restart the server. For a deployed site, set it to that site's public base URL.

Once the server prints that it is listening, open <http://localhost:3000/>. Leave the terminal running while using the site. Stop it with `Ctrl+C`.

**Access note:** Login has been removed. Anyone who can reach the app can view and change inventory, record sales, and view sales data. Keep it on a trusted private network; do not expose it publicly unless access controls are added.

For development with automatic restart, use `npm run dev` instead of `npm start`.

## Existing Supabase data

The app expects the existing `products` and `sales` tables. Product sizes are stored as separate rows in `products`, so the multi-size stock form sends one existing inventory request for each size. The billing basket sends one existing sale request per product-size line. No schema or Supabase configuration changes are needed for these interface features.

Expected product fields: `id`, `name`, `category`, `size`, `price`, `stock`.

Expected sale fields: `id`, `product_id`, `product_name`, `quantity`, `total`, `created_at`.

The existing sales endpoint records and updates each line individually. If one line fails after others complete, those earlier sales remain saved; the interface reports this and keeps the remaining lines in the basket.


## New Smart Store Insights (no new Supabase tables)

The Smart Insights page adds five features using only the existing `products` and `sales` tables and existing API endpoints:

1. **Smart Reorder Planner** – estimates a 14-day stock requirement from each item's recorded sales during the last 30 days and suggests a replenishment quantity.
2. **Slow-Moving Stock Alert** – lists in-stock product variants with no recorded sale during the last 30 days, helping the manager review items that may need attention.
3. **Size Gap Finder** – groups variants by product and category, then highlights standard sizes that are not listed or currently have zero stock.
4. **Weekly Sales Pulse** – compares revenue from the latest seven days with the previous seven days and displays a simple next-week estimate based on the latest week.
5. **One-Click Business Report** – downloads inventory and sales history in a CSV file that can be opened in Excel or imported into Power BI.

These are read-only analysis and export features. They do not insert, update, or delete any database records and do not require SQL scripts, new tables, or new Supabase columns. The reorder and sales estimates are basic planning indicators, not guaranteed predictions. The 30-day and 14-day calculations use the dates and quantities already present in sales history.

## Three more Smart Store features (no new Supabase tables)

The latest update adds three separate pages to the left navigation. They reuse the existing `/api/inventory` and `/api/sales` endpoints:

6. **Inventory Health Score** – calculates an indicative score from out-of-stock variants, low-stock variants and variants with no recorded sales in the last 30 days. The score is a simple project-level indicator, not a standard retail KPI.
7. **Sales Day Analyzer** – groups recorded revenue and units sold by weekday to show which days have historically performed better.
8. **Discount Simulator** – lets the manager select a product and preview a discounted selling price and customer savings. It is a what-if calculator and does not change product prices or database records.

All three pages appear individually in the left sidebar. No new Supabase tables, columns, SQL scripts, or dependencies are required.
=======
# qr-clothing-inventory
QR-Based Clothing Inventory and Sales Tracking System
>>>>>>> 25eb1502161189f55f81155d5431ea081516ce05
