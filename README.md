# StitchFlow

Offline-first Windows desktop app for running a clothing factory: purchasing, production, finished inventory, and sales, with an Arabic-first interface.

## Stack

- **Desktop shell:** Electron
- **Frontend:** React, Vite, TypeScript, TanStack Query, React Router
- **Backend:** local Express API (TypeScript), validated with Zod, secured with Helmet, JWT, and rate limiting
- **Database:** SQLite through better-sqlite3, with SQL migrations
- **Tests:** Vitest and Supertest

## Features

- Login and role-based authentication
- Master data management
- Purchasing: receivings, supplier payments, ledger, and adjustments
- Production tracking and finished-goods inventory
- Sales invoices and customer payments
- Barcode and QR code generation, Excel import and export
- Fully offline: the backend and database run locally on the user's machine

## Screenshots

| Dashboard | Stock reports |
|---|---|
| ![Dashboard](visual_test_output/dashboard-ar.png) | ![Stock reports](visual_test_output/stock-reports-ar.png) |

## How to run

Requirements: Node.js 20+ and npm.

```bash
npm install
cp backend/.env.example backend/.env   # then set JWT_SECRET and the default admin password
npm run db:migrate
npm run db:seed
```

Run the backend and the frontend in two terminals:

```bash
npm run dev:backend
npm run dev:frontend
```

Or open the desktop app in development:

```bash
npm run dev:electron
```

Other commands: `npm run build`, `npm run lint`, `npm test`. Build a Windows installer with `npm --workspace electron run build`.

## Status

In active development. The scaffold, authentication, master data, purchasing, production and finished inventory, and sales with customer payments are implemented and verified. The packaged Electron smoke test is still pending.

## Documentation

Design and planning documents are in `PROJECT_GENERAL_REFERENCE.md`, `PROJECT_FULL_IMPLEMENTATION_PLAN.md`, and `docs/source/`.
