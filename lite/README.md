# Quote.Noble Lite

A separate lightweight contractor quoting and invoicing app.

## MVP features
- Create and edit quotes and invoices
- Customer directory
- Line items, quantities, unit prices, tax and totals
- Print or save documents as PDF using the browser print dialog
- Business details and default tax setting
- Installable PWA shell

## Data and security
This first MVP stores information in browser localStorage on the current device. It is intentionally separate from the full Quote.Noble Supabase/customer database and does not read, write, or migrate full-app customer records. Clearing browser storage can remove Lite data. Cloud accounts, secure backup, sharing and online customer approval are not included yet.

## Deploy
Deploy this folder as the project root for a separate Vercel project. Do not attach the production Quote.Noble domain or production Supabase credentials.
