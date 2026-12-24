# Sales & Enquiry Management

A responsive sales workspace designed around the enquiry-to-opportunity workflow for an industrial pumps and equipment business.

## Run locally
```bash
npm install
npm run dev
```

Create a production build with `npm run build`.

## Current modules
- **Dashboard** — live totals from saved enquiry records, six-month enquiry activity, all opportunity stages and open pipeline value.
- **Enquiries** — create, edit, view and delete enquiries; search across customer/contact/requirement fields, stage/owner/priority/date filters, sorting and pagination.
- **Customers** — searchable customer account directory with account-level enquiry totals, active and won counts, value and recent opportunities.
- **Sales pipeline** — visual opportunity stages with quick stage updates.
- **Follow-ups** — schedule, assign, edit, reschedule, complete and delete follow-up activities; overdue tracking, customer entry and links to related enquiries.
- **Communication history** — add customer call summaries and internal notes to an enquiry; stage changes are recorded automatically.
- **Reports** — stage and enquiry-source breakdowns, open pipeline and won value, win rate, salesperson summary and CSV export.
- **Settings** — persist workspace identity, sales email and currency preferences; manage sales team members, and export/restore enquiries, follow-ups, team and workspace preferences using a versioned JSON backup.

## Workflow
Receive an enquiry → capture customer and requirement details → qualify and progress the opportunity → record communication → schedule the next follow-up → track quotation progress and won/lost outcome.

## Current implementation boundary
This version is frontend-only. Enquiries, activity history, follow-ups and preferences are stored in the current browser using localStorage. JSON backup/restore helps move or preserve enquiry and follow-up records, but it does not synchronize data between users or devices. There is no shared database, authentication, live website-form integration, email/WhatsApp integration or automatic reminder service connected yet. Those require confirmed requirements and backend/service integration.
