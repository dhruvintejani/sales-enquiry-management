# Sales & Enquiry Management

A responsive sales workspace designed around the enquiry-to-opportunity workflow for an industrial pumps and equipment business.

## Run locally
```bash
npm install
npm run dev
```

Create a production build with `npm run build`.

## Current modules
- **Dashboard** — enquiry totals, active opportunities, pending follow-ups, won value and activity charts.
- **Enquiries** — create, edit, view and delete enquiries; search, stage/owner/priority/date filters, sorting and pagination.
- **Customers** — customer directory derived from enquiry records.
- **Sales pipeline** — visual opportunity stages with quick stage updates.
- **Follow-ups** — schedule, assign, edit, reschedule, complete and delete follow-up activities; overdue tracking.
- **Communication history** — add customer call summaries and internal notes to an enquiry; stage changes are recorded automatically.
- **Reports** — stage breakdown, team summary and CSV export of enquiry records.
- **Settings** — persist workspace identity, sales email and currency preferences in the browser.

## Workflow
Receive an enquiry → capture customer and requirement details → qualify and progress the opportunity → record communication → schedule the next follow-up → track quotation progress and won/lost outcome.

## Current implementation boundary
This version is frontend-only. Enquiries, activity history, follow-ups and preferences are stored in the current browser using localStorage. There is no shared database, authentication, live website-form integration, email/WhatsApp integration or automatic reminder service connected yet. Those require confirmed requirements and backend/service integration.
