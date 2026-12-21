# My Savings – Personal Savings Tracker

A lightweight, offline-first Progressive Web App for tracking personal savings in Ghana Cedis.

## Features
- Flexible deposits and withdrawals, including multiple transactions per day
- Daily and monthly savings targets
- Dashboard, transaction history, search and filters
- Edit and delete transactions
- Monthly summaries and six-month chart
- JSON backup export and restore
- IndexedDB local storage; no login or server database
- Service-worker caching for offline use after the first successful visit

## Deploy to Cloudflare Pages
This is a static site with no build command and no framework.
1. Connect this GitHub repository to Cloudflare Pages.
2. Set the production branch to main.
3. Leave the build command empty.
4. Set the build output directory to / (or the repository root, depending on the Cloudflare setup screen).
5. Deploy.

## Local testing
Serve this folder on localhost, for example: python -m http.server 8000. Then open http://localhost:8000.

## Data and privacy
Savings records and targets are stored in IndexedDB in the browser profile on this device. They are not synchronized to a cloud account. Export backups regularly. Clearing site data, uninstalling/resetting the browser, or losing the device can remove locally stored records.