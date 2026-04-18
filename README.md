# Razorpay AT Dashboard

Internal analytics dashboard for tracking Razorpay subscriptions and reconciling payment records against AccessType (AT) subscription data.

**[Live Demo →](https://suhasbhandari-pm.github.io/Razorpay-AT-Public/)**

---

## Why this exists

Razorpay's own dashboard is inflexible — it surfaces payment transactions but doesn't present data in the form a subscription business actually needs. It has no view of plan mix, renewal health, upcoming charge schedules, or churn signals.

The publication also runs AccessType as its subscription management platform, which holds richer subscriber data than Razorpay: plan names, renewal numbers, subscription lifecycle dates, and subscriber identity. Neither system alone gives a complete picture.

This dashboard was built to bridge both: pull from Razorpay and AccessType, normalise and reconcile the records, and surface the subscription analytics that the native dashboards don't provide. The longer-term goal is real-time business analytics — ARR, churn, renewal rates — and tracking marketing conversion funnels from acquisition through to paid subscription.

---

## What it does

Three tabs:

**Subscriptions** — tracks all Razorpay subscriptions across plans. Filterable by date range and plan. Shows KPI cards (total, active, created, halted/cancelled, upcoming charges), status breakdown, upcoming charge schedule, and a full sortable subscriptions table.

**Revenue** — daily gross collections trend (Chart.js bar chart), payment summary cards (gross, net settlements, fees + tax), and a filterable payments table with amount and method filters.

**Reconcile** — cross-matches Razorpay payment records against AccessType invoice records by pay ID, email, sub ID, and amount. Produces matched / mismatch / RP-only / AT-only results. Includes a searchable results table and a plan/price group summary.

---

## How the live version works

The production app runs on Google Apps Script with a Google Sheets backing store:

1. **Extract** — generate date-ranged console scripts for the Razorpay dashboard and AccessType admin. Paste and run to pull payment JSON from both systems.
2. **Sync** — paste the three payloads (RP payments, RP subscriptions, AT invoices) into the sync form. The app normalises, deduplicates, and upserts records into four Sheets tabs (`rp_payments`, `rp_subscriptions`, `at_payments`, `reconcile_results`).
3. **Reconcile** — runs a match algorithm across all pay IDs: matches on sub ID → email → amount; flags mismatches and one-sided records.
4. **Search** — full-text and column-level filtering across all reconcile fields, plus group summaries by plan and price.

This public repo contains a static demo with dummy data. All reconciliation logic runs client-side in vanilla JS.

---

## Roadmap

**Acquisition-to-payment funnel** is the next planned capability. No single system currently has the full picture:

- GA4 knows acquisition source (Google Ads, Meta Ads, organic) and on-site behaviour up to checkout
- AccessType knows when a subscription was created and the subscriber's identity
- Razorpay knows when the first payment was captured and every renewal thereafter

The gap is that UTM parameters from ad clicks are not yet being captured at checkout and passed into Razorpay `notes` or AccessType subscriber metadata. Once that instrumentation is in place, this dashboard can close the loop: acquisition source → subscription created → first payment → renewal vs churn, with cost-per-acquisition and LTV-by-channel breakdowns that none of the three platforms can show independently.

---

## Stack

- Google Apps Script (backend, live version)
- Google Sheets (storage, live version)
- Vanilla JS + Chart.js (frontend)
- GitHub Pages (static demo)
