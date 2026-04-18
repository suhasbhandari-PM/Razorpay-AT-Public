# Changelog

## v0.3 — Reconcile tab (April 2026)

- Added AT/RP Reconcile tab: cross-matches Razorpay payment records against AccessType invoice records
- Reconciliation algorithm matches on sub ID, email, and amount; classifies each payment as matched / mismatch / RP-only / AT-only
- Search results table with pay ID / sub ID / email / status / payment kind filters
- Group summary by plan and by price
- Live version generates console scripts to extract data from Razorpay and AccessType dashboards, accepts JSON payloads, and stores normalised records to a Google Sheets backing store

## v0.2 — Revenue tab (March 2026)

- Added Revenue tab: daily gross collections trend chart (Chart.js)
- Summary cards: gross collections, net settlements, total fees + tax
- Payments table with amount and payment method filter chips
- Client-side sort by amount, method, and captured date

## v0.1 — Subscriptions tab (December 2025)

- Initial build: Razorpay subscriptions view
- KPI cards: total, active, created, halted/cancelled, upcoming charges, average quantity
- Status breakdown panel and upcoming charges schedule
- Full sortable subscriptions table with date range and plan filters
- Motivation: Razorpay's native dashboard does not surface plan mix, renewal health, or upcoming charge data in a usable form for a subscription business
