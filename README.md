# Payment Tracker

A small full-stack app for one person who is owed a fixed payment every Friday. It shows which weeks were paid,
underpaid or missed, and keeps the sender's and receiver's screenshots as proof of each transfer.

![.NET 8](https://img.shields.io/badge/.NET-8-512BD4)
![React 19](https://img.shields.io/badge/React-19-149ECA)
![Tailwind CSS 3](https://img.shields.io/badge/Tailwind_CSS-3-38BDF8)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1)

## What it does

- Lists every Friday in a month with its status: paid, underpaid, missing or skipped
- Totals received against expected, with counts of missing and underpaid weeks
- Logs a payment with two screenshots, which can be pasted straight from the clipboard
- Skips a whole month, so it does not count as missing
- Light and dark themes, usable on a phone

## How it is built

A React single-page app (Vite, plain JavaScript) calls a .NET 8 Minimal API. EF Core stores payments in PostgreSQL,
and the images go to Cloudinary.

- **The schedule is computed, not stored.** Fridays are generated for the requested month and matched to payments by
  expected date, so there are no placeholder rows to create or clean up
  ([`PaymentScheduleService.cs`](server/PaymentTracker.Api/Services/PaymentScheduleService.cs)).
- **Pasted screenshots go to the right slot.** The form listens for paste events, fills the sender image first, then the
  receiver image ([`LogPaymentModal.jsx`](client/src/components/LogPaymentModal.jsx)).
- **Cold starts are explained.** Free hosting puts an idle API to sleep, so a slow first load shows a progress bar and
  then a hint. The percentage is an estimate based on elapsed time
  ([`WakingIndicator.jsx`](client/src/components/WakingIndicator.jsx)).

## Run it locally

You need the .NET 8 SDK, Node.js 20.19 or newer, a PostgreSQL database, and a Cloudinary account for saving payments.

```bash
# Terminal 1: API on http://localhost:5280, creates its tables on startup
cd server/PaymentTracker.Api
export ConnectionStrings__Default="<your PostgreSQL connection string>"
export Cloudinary__CloudName="<name>" Cloudinary__ApiKey="<key>" Cloudinary__ApiSecret="<secret>"
dotnet run

# Terminal 2: web app on http://localhost:5173
cd client
npm install
npm run dev
```

In PowerShell, set each variable with `$env:NAME = "value"` instead of `export`.

Also configurable: `AllowedOrigins` (CORS), `PaymentTracker__ExpectedWeeklyAmount`, `PaymentTracker__Currency`, and
`VITE_API_URL` for the client build. [`render.yaml`](render.yaml) describes a deployment of both parts to Render.

## Status and limitations

- **There is no authentication.** Anyone who can reach the API can read and add payments, so keep it on a private
  network or put a login in front of it.
- One payer and one weekly amount. The first month shown, January 2026, is fixed in the client.
- Payments cannot be edited or deleted in the app. If a Friday is logged twice, the most recently received payment counts.
- There are no automated tests.
