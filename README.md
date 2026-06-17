# Westlake Tree Experts App v2

GitHub Pages/local-storage business app for Westlake Tree Experts.

## Included

- Westlake Tree Experts logo and app icons
- Dashboard with clickable cards
  - Revenue This Month -> Reports
  - Open Invoices -> filtered invoice list
  - Paid Invoices -> filtered invoice list
  - Open Estimates -> filtered estimate list
  - Jobs Scheduled -> scheduled jobs
- Customers with property address, notes, history, last service date, and lifetime revenue
- Invoices and estimates with line items, tax toggle, payment instructions, signature capture, and print/PDF view
- Estimates can be approved, scheduled as jobs, and converted to invoices
- Invoices track paid amount, partial payments, balance due, and paid status
- Record Payment flow shows customer name, invoice number, and balance due
- Jobs with upcoming/calendar/completed/all views
- Reports with revenue by month, service, category, and customer
- Backup/export and import tools
- Offline-ready service worker

## Deploy to GitHub Pages

1. Upload all files in this folder to a GitHub repository.
2. In GitHub, open Settings -> Pages.
3. Set source to the main branch and root folder.
4. Open the GitHub Pages URL on your phone.
5. Use Safari share button -> Add to Home Screen.

## Notes

This version stores data on the device using browser local storage. Use Export Backup regularly. Supabase/multi-phone sync can be added later.
