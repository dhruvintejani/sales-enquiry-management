# Sales & Enquiry Management

A configurable sales workspace for managing customer enquiries, opportunity progress, customer relationships, team ownership, follow-ups and sales reporting.

## Run locally
```bash
npm install
npm run dev
```

Create a production build with `npm run build`.

## Included sample workspace
The first launch is populated with interconnected fictional data: 36 enquiries across 18 fictional industrial businesses, six fictional sales-team members, 14 linked follow-up activities and activity histories. Contact emails use the reserved `.example` domain and phone values are deliberately invalid placeholders. The data is generated relative to the current date and is intended for demonstration and testing only. It contains no real customer records.

## Current modules
- **Dashboard** — live totals from saved enquiry records, six-month enquiry activity, all opportunity stages and open pipeline value.
- **Enquiries** — create, edit, view and delete enquiries; search across customer/contact/requirement fields, stage/owner/priority/date filters, sorting and pagination.
- **Customers** — searchable customer account directory with account-level enquiry totals, active and won counts, value and recent opportunities.
- **Sales pipeline** — visual opportunity stages with quick stage updates.
- **Follow-ups** — schedule, assign, edit, reschedule, complete and delete follow-up activities; overdue tracking, customer entry and links to related enquiries.
- **Communication history** — add customer call summaries and internal notes to an enquiry; stage changes are recorded automatically.
- **Sales team** — add and remove team members, see assigned workload and outcomes, and reassign all owned enquiries and follow-ups before removing an active salesperson.
- **Reports** — stage and enquiry-source breakdowns, open pipeline and won value, win rate, team summary and CSV export.
- **Settings** — persist workspace identity, sales email and currency preferences; export and restore enquiries, follow-ups, team and workspace preferences using a versioned JSON backup with record, date and relationship validation.

## Workflow
Receive an enquiry → capture customer and requirement details → qualify and progress the opportunity → record communication → schedule the next follow-up → track quotation progress and won/lost outcome.

## Current implementation boundary
This version is frontend-only. Enquiries, activity history, follow-ups, team members and preferences are stored in the current browser using local storage. JSON backup/restore helps move or preserve workspace data, but it does not synchronize data between users or devices. There is no shared database, authentication, live website-form integration, email/WhatsApp integration or automatic reminder service connected yet. Those require backend and service integration.
