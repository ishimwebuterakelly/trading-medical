# TradeFlow — Trading Management System

A Node.js + Express + SQLite business-management app rebuilt from the supplied ZIP project. The original archive is not modified. The app creates a separate `trading.db`; it does not import attendance data.

## Requirements
- Node.js 22.5+ (uses Node's built-in `node:sqlite`)
- npm

## Run locally
1. Extract the ZIP.
2. Open the extracted folder in VS Code or a terminal.
3. Run `npm install`
4. Run `npm start`
5. Visit `http://localhost:3000`

## First login
- Email: `admin@trading.local`
- Password: `Admin@12345`

Change the default password before real use. Set a long random `SESSION_SECRET` environment variable and use HTTPS and a persistent production session store before exposing this app to a network.

## Features
- Dashboard with daily/monthly sales, estimated gross profit less expenses, recent sales and low-stock alerts
- Product, category, customer and supplier management
- Sales and purchase transactions with stock validation and automatic inventory movements
- Customer balances, receipt of customer payments, supplier payment records
- Expenses and date-filtered reports with top-selling products
- Manual stock adjustments and movement history
- Sales returns with quantity validation and automatic stock restoration
- Printable sales invoices with business profile, currency and footer settings
- Admin/staff accounts, admin-only settings and audit log
- CSV exports and admin-only SQLite database backup download
- Responsive browser interface

## Important notes
- Currency defaults to INR. An administrator can change the display currency in Settings.
- This is a small-business management starter, not a certified accounting, tax, payroll, or statutory invoicing package. Verify local tax, invoice, privacy, backup and accounting requirements before production use.
- Test with sample records and keep independent backups. The included local session store is not suitable for a multi-server production deployment.


Frontend asset fix: Express now serves files from `public/` using `express.static` before the fallback route. The server contains one `app.listen()` call. If port 3000 is busy, in PowerShell run `$env:PORT=3001` then `npm start`, and open http://localhost:3001.
