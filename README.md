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
- **Enquiries** — create, edit, view and delete enquiries; search across customer/contact/requirement fields, stage/owner/priority/date filters, editable enquiry dates, sorting and pagination.
- **Customers** — searchable customer account directory with account-level enquiry totals, active and won counts, value and recent opportunities.
- **Sales pipeline** — visual opportunity stages with quick stage updates.
- **Follow-ups** — schedule, assign, edit, reschedule, complete and delete follow-up activities; overdue tracking, search and owner/status filters, customer entry and links to related enquiries.
- **Communication history** — add customer call summaries and internal notes to an enquiry; stage changes are recorded automatically.
- **Sales team** — add and remove team members, see assigned workload and outcomes, and reassign all owned enquiries and follow-ups before removing an active salesperson.
- **Reports** — stage and enquiry-source breakdowns, open pipeline and won value, win rate, team summary and CSV export.
- **Settings** — persist workspace identity, sales email and currency preferences; export and restore enquiries, follow-ups, team and workspace preferences using a versioned JSON backup with record, date and relationship validation; clear enquiry and follow-up records while retaining workspace settings and team members.

## Workflow
Receive an enquiry → capture customer and requirement details → qualify and progress the opportunity → record communication → schedule the next follow-up → track quotation progress and won/lost outcome.

## Architecture and data storage
This project is intentionally a standalone, frontend-only application. All features run in the browser, and enquiries, activity history, follow-ups, team members and preferences are stored locally using browser local storage. JSON backup/restore lets the user preserve or move workspace data manually. There is no backend, database, authentication, login, user account, server-side integration or external service in this project; none is required for its intended scope. Data remains in the browser where it was entered, so export a backup before clearing browser data or moving to another device.
