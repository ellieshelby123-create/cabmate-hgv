# CabMate HGV

A mobile-first cab-side companion for UK HGV drivers, organised around three areas:

- **Driver Tools:** walkaround checklist, reversing guidance, unit converter and drivers' hours quick reference.
- **Driver Diary:** record each shift, vehicle/trailer, times, route/work, odometer readings, deliveries, breaks and follow-up issues. CabMate generates a daily summary, totals recent mileage and deliveries, and exports entries to CSV.
- **Driver Knowledge:** searchable reference sections for coupling/uncoupling, vehicle checks, bridge heights, driving rules, reversing, load security, breakdowns, fuel/AdBlue, delivery paperwork and incidents.

## Privacy and data

Diary entries and company contact details are saved in local browser storage on this device. They are not synchronised to an account or employer. Clearing browser/site data may remove them. Export a CSV backup periodically. Do not use the diary as a replacement for legally required tachograph records, defect reporting systems, timesheets or your operator's approved records.

## Publish with GitHub Pages

This repository uses the original GitHub Pages branch publishing setup. In **Settings → Pages**, choose **Deploy from a branch**, select **main** and **/(root)**, then Save. GitHub will build and publish updates automatically when changes are pushed to the main branch.

Expected site address:

https://ellieshelby123-create.github.io/cabmate-hgv/

After the site is live, open it in Safari on iPhone, tap **Share → Add to Home Screen**. On Android, use the browser menu and choose **Install app** or **Add to Home screen**. The service worker caches the main app for offline use after the first successful online visit.

## Important review before commercial use

CabMate is a general learning aid, not official DVSA material, legal advice, a formal driver qualification or a substitute for practical training, current legislation, vehicle manuals, site rules or an operator's procedures. Reversing advice is generic and must be checked against practical training and site-specific risk assessments. A competent transport manager should review and approve the content and any company-specific edition before it is issued to drivers.

## Development

The app is a lightweight Progressive Web App (PWA). It is not currently a native iOS or Android store package.
