# AquaFinance

A phone-first interface for running the money side of a shrimp farm: expenses, harvest sales, leases, salaries and stock, site by site.

**This is a front end.** It uses sample data kept in the browser. There is no server yet, and the sign-in screen does not check accounts.

![Dashboard and harvest sales screens](docs/screens.jpg)

## What it covers

- **Dashboard:** expenses, revenue, profit and pending dues for each site
- **Masters:** sites, ponds, workers, suppliers, buyers, stock and ledgers
- **Operations:** attendance, feeding, electricity and vehicles
- **Finance:** purchases, payments, leases, harvest sales and Tally-style ledger notes
- **Reports**

## Run it

```bash
git clone https://github.com/FNAIENNN/aqua-harvest-hub.git
cd aqua-harvest-hub
npm install
npm run dev
```

## Built with

React, TypeScript, TanStack Router and Start, Tailwind CSS, Radix UI, Recharts and Capacitor for Android. Started from a Lovable template.
