# Bills & Credit Card Payment Monitoring — Setup

A web-based system to monitor credit cards and all recurring bills: due dates, payment status, credit-card details, reminders, and reports. Backed by Supabase (cloud database), so your whole team/family sees the same live data from any device.

## What's included
- **index.html** — the complete app (single file: login, dashboard, bills, accounts, reports).
- Cloud database already created with tables and sample data.

## Backend (already done)
- Project: **bom-system** · Region: ap-southeast-1
- Tables (prefixed `bills_` so they stay isolated from your other apps in this project):
  `bills_accounts`, `bills_statements`, `bills_payments`, `bills_profiles`, plus a `bills_overview` view that computes balances, status, and overdue flags.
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
- **Reports** — paid vs outstanding, spending by account, and monthly billed-vs-paid.

Status (paid / partial / unpaid / overdue) is computed automatically from payments vs. amount due and the due date.

## Note on sample data
The app comes pre-loaded with example accounts and bills so you can explore immediately. Delete them anytime from **Cards & Accounts** (deleting an account removes its bills/payments) or replace with your real data.
