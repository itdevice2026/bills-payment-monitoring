# Bills & Credit Card Payment Monitoring — Setup

A web-based system to monitor credit cards, recurring bills, and amortized loans (car loan / mortgage): due dates, payment status, credit-card details, amortization schedules, and reports. Backed by Supabase (cloud database), so your whole team/family sees the same live data from any device.

## What's included
- **index.html** — the complete app (single file: login, dashboard, bills, loans & mortgage, transactions, accounts, reports).
- Cloud database already created with tables and sample data.

## Backend (already done)
- Project: **bom-system** · Region: ap-southeast-1
- Tables (prefixed `bills_` so they stay isolated from your other apps in this project):
  `bills_accounts`, `bills_statements`, `bills_payments`, `bills_profiles`, plus a `bills_overview` view that computes balances, status, and overdue flags.
  Loans: `bills_loans`, `bills_loan_schedule`, `bills_loan_payments`, with views `bills_loan_installments` (per-installment status) and `bills_loans_overview` (per-loan rollup), plus the `bills_generate_loan_schedule(loan_id)` function that builds the amortization table.
  Transactions: the `bills_transactions` view unions bill payments and loan payments into one ledger with account/loan context.
  Receipts: files live in the private Supabase Storage bucket `bills-receipts` (10 MB per file, images and PDF only); the payment row stores `receipt_path` + `receipt_name`. Only signed-in users can read them, and the app opens each one through a signed link that expires after 5 minutes.
- Row Level Security is ON. Any signed-in user has full access (shared workspace); the public/anon key cannot read your data.

## Run it

**Option A — open locally**
Double-click `index.html`. It connects to the cloud database, so data is shared across everyone who logs in.

**Option B — host it (recommended for a team/family)**
Upload `index.html` to any static host (Netlify, Vercel, GitHub Pages, or Supabase Storage) so everyone has a URL. No build step needed.

## First login
1. Open the app and click **Create an account** — enter email + password.
2. By default Supabase emails a confirmation link. Either:
   - Click the link in that email, then sign in, **or**
   - Turn off confirmation: Supabase Dashboard → **Authentication → Providers → Email** → disable *Confirm email* (fine for a small trusted team).
3. Each family/team member signs up the same way. Everyone shares the same bills data.

## Using it
- **Dashboard** — KPIs (total outstanding, overdue, due this week, paid this month), a "Needs Attention" list (overdue + due within 10 days), and charts.
- **Bills** — every statement with search/filter; **Pay** records a payment (full or partial), **Edit** updates details.
- **Cards & Accounts** — add credit cards (with credit limit + live utilization bar) and any biller (Meralco, Maynilad, PLDT, loans, rent…). Set statement/due days and autopay.
- **Loans & Mortgage** — any amortized loan with a full amortization tracker. Built-in types: car/auto, housing/mortgage, motorcycle, personal, salary/multi-purpose, appliance/gadget installment and business — or pick **Other (specify)** and type your own label (e.g. "Truck Financing", "Cooperative Loan"). Enter the amount financed, annual interest rate, rate basis (diminishing balance or add-on/flat), term in months and first due date; the database generates the complete month-by-month schedule with the principal/interest split, and the app shows payoff progress %, outstanding principal, monthly amortization, next due date, installments paid vs remaining, total interest, and maturity date. Record a payment against any installment; overdue and due-soon amortizations also surface on the Dashboard.
- **Transactions** — one ledger of every payment made, bills and loans together. Filter by source, category, method and date range, or search a payee, reference/OR number or note; the KPI strip retotals as you filter. **+ Record Payment** posts a payment against any outstanding bill or loan installment from a single screen, **Edit** corrects a posted payment (and attaches, replaces or removes its receipt), **Void** removes one and recalculates the balance, and **⬇ CSV** exports exactly what is on screen.

### Receipts
Every payment screen — bills, loan installments and **+ Record Payment** — has a **Receipt / proof of payment** box. Attach a photo of the OR, a screenshot of the bank confirmation, or a PDF statement (max 10 MB). Attached payments show a **📎 Receipt** link in the payment history and in the Transactions ledger; clicking it opens the file in a new tab. Deleting or voiding a payment deletes its receipt file too.
- **Reports** — paid vs outstanding, spending by account, monthly billed-vs-paid, plus loan totals and a principal / interest / charges breakdown per loan.

### Loan notes
- **Diminishing balance** — interest is charged on the remaining balance each month (typical for Pag-IBIG and bank housing loans). The monthly amortization is computed with the standard annuity formula.
- **Add-on (flat) rate** — interest is `principal x rate x years`, spread evenly across the term (common for Philippine auto loans).
- Leave **Monthly amortization** blank to let the system compute it, or type the figure your lender quoted and the schedule will be built around it.
- **Other monthly charges** (MRI, fire insurance, service fees) are added on top of every installment.
- **Rebuild schedule** (inside the amortization schedule window) regenerates the table after you change loan terms. Installments that already have recorded payments are preserved.

Status (paid / partial / unpaid / overdue) is computed automatically from payments vs. amount due and the due date.

## Note on sample data
The app comes pre-loaded with example accounts and bills so you can explore immediately. Delete them anytime from **Cards & Accounts** — deleting an account removes its bills and payments.

**Loans & Mortgage starts empty** — the sample loans were removed on 28 Aug 2026. Click **+ Add Loan** and enter your real loan; deleting a loan later (Edit → Delete) removes its schedule and payments with it.

A dated backup of the previous single-file app is kept beside it as `index.backup-YYYY-MM-DD.html` — safe to delete once you're happy with the new version.
