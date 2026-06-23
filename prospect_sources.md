# AppointmentLedger No-Send Prospect Source Pack

Updated: 2026-06-23 20:12 CEST
Status: internal business-development artifact. Do not send messages or scrape/private-enrich without Curi approval.

## Revenue goal for this pack

Build a first manual prospect shortlist for the €49 cleanup pack:

> Send/export one redacted month of calendar appointments. Get back an invoice-ready ledger CSV with client mapping, duration, rate, amount, source event, and missing-info flags.

The target is not a broad SaaS pitch. The ask is: “Do you invoice from calendar sessions, and would a €49 cleanup/export save invoice-day admin?”

## Source lanes checked this run

2026-06-22 add-on: added `prospect_qualification_sheet.csv` to the repo as a no-send spreadsheet schema for manual lead capture. It keeps the list focused on public business info, visible session/rate signals, calendar/booking signals, fit reason, poor-fit risk, and the approval boundary before contact.

2026-06-23 scout refresh: reconfirmed that the bottleneck is **not** category proof; it is Curi approval/push/auth and a tiny no-send-to-send batch. Public AppointmentLedger page returns `200`, but the public sample CSV still returns `404` because the local repo is ahead of GitHub Pages. HN gives a direct freelancer quote for the exact workflow: “all I ever enter is what was in my Google Calendar in the first place,” wanting calendar data into a spreadsheet because Zapier/automation and calendar-to-sheets add-ons were unreliable. A 2026 Timescanner HN launch repeats the paid category: freelancer needed to calculate client hours and “easily generate their invoices at the end of the month” without another SaaS, using iCal events as source. Flowlance pricing remains live at `$19/mo`, `$39/mo`, `$99/mo` and explicitly sells calendar-to-invoice for tutors/session solopreneurs.

| Lane | Source | URL | Live check | Why useful | First filter |
|---|---|---|---|---|---|
| Interpreters/translators | CIOL Find a Linguist | https://www.ciol.org.uk/find-a-linguist | 200; page title says translator, interpreter, teacher/tutor directory | Public profiles for accredited linguists; matches first wedge and may reveal independent contact pages | Solo/freelance profile + interpreting/translation + public contact/website |
| Interpreters/translators | NAATI Online Directory | https://directory.naati.com.au/ | 200; directory app live | Searchable certified translator/interpreter directory; useful for geography-specific source pass | Independent practitioners; avoid agencies/enterprise procurement |
| Interpreters/translators | ATA Directory | https://www.atanet.org/directory/ | 403 from local cron, but known public directory page should be checked manually/browser if needed | Large US translation/interpreting directory | Public website/contact + repeat-client service language |
| Tutors | Tutor Hunt | https://www.tutorhunt.com/ | 200; private tutor directory title/description visible | Tutors often sell lessons/packages and can have recurring sessions | Independent tutor with visible lesson pricing/schedule/contact |
| Tutors | Superprof | https://www.superprof.com/ | 403 from local cron | Large tutor marketplace; use only for category language, not outbound unless public independent contact exists | Avoid platform-only contact dependence |
| Trainers | Fyt / FindYourTrainer | https://findyourtrainer.com/start/home/ | 200; starting at $29/session | Session-based personal training language; pricing proof | Trainers with independent business/contact beyond platform |
| Coaches | Noomii | https://www.noomii.com/ | 200; coach directory title/description visible | Coaches publish niches and often sell recurring sessions | Independent coaches with calendar/session booking but no obvious accounting suite |

## Manual lead-list workflow

1. Open each source lane in a normal browser.
2. For each candidate, capture only public business information:
   - persona;
   - name/business;
   - public profile URL;
   - independent website/contact page if visible;
   - service type;
   - visible appointment/session/package language;
   - visible pricing/rates if public;
   - visible booking/calendar/payment tools;
   - reason AppointmentLedger may help;
   - poor-fit risk.
3. Qualify only if at least two are visible:
   - bills by session/hour/appointment;
   - repeat clients or recurring appointments;
   - multiple clients/rates/packages;
   - booking/calendar flow but no obvious all-in-one accounting stack;
   - manual admin/invoice/schedule pain language.
4. Deprioritize regulated/medical/legal/child-data-heavy work, platform-only workers, or anyone already fully embedded in booking + payment + invoicing.

## Approval-ready first outreach variants

### Email / website contact form — interpreter or translator

Subject: Quick question about monthly session invoices

Hi {{first_name}},

I’m building AppointmentLedger, a tiny calendar-to-invoice-ledger service for appointment/session workers. It is deliberately not a booking app or accounting suite.

The launch offer is simple: send/export one redacted month of calendar appointments and get back an invoice-ready CSV ledger with client, date, duration, rate, amount, source event, and missing-info flags.

Do you currently rebuild interpreting/translation session invoices from a calendar or spreadsheet? If yes, would a €49 cleanup/export save enough admin to be useful?

Page: https://ctwhome.github.io/appointmentledger/

— Jesse / CTW

### Email / website contact form — tutor or private teacher

Subject: Do you invoice from lesson calendars?

Hi {{first_name}},

I’m building a cheaper, narrower alternative for tutors/private teachers who already schedule lessons in Google Calendar or Apple Calendar but still rebuild invoice ledgers manually.

The first offer is a €49 cleanup pack: one redacted month of calendar appointments converted into an invoice-ready CSV with clients, durations, rates, cancellations/missing notes, and source events.

Does that match your invoice workflow at all, or are lessons already handled by a booking/payment tool?

Page: https://ctwhome.github.io/appointmentledger/

— Jesse / CTW

### LinkedIn DM — concise version

Hi {{first_name}} — quick workflow question. Do you ever invoice from sessions already sitting in Google/Apple Calendar? I’m building AppointmentLedger: calendar export → client/rate cleanup → invoice-ready CSV. First offer is a €49 cleanup pack, not a booking/accounting suite. Worth asking you about, or not your workflow?

### Community/forum post draft — only if Curi approves posting

Title: Do any appointment/session freelancers still invoice from calendar exports?

I’m building a tiny tool/service for people who already track billable sessions in Google/Apple Calendar but rebuild invoices in spreadsheets at month-end.

The wedge is intentionally small: upload/export calendar CSV/ICS → review clients/rates/missing info → export invoice-ready ledger. No booking, payments, accounting, tax, or client portal.

If you bill clients by appointment/session/hour: what does invoice day look like, and would a €49 manual cleanup/export for one redacted month be useful?

## Sample deliverable asset

Repo/public file: `sample_cleanup_ledger.csv`.

Use it in outreach only as a concrete artifact, not a promise of accounting/tax correctness. It demonstrates the sellable output columns: source event date, start/end, duration, client/project, service type, currency/rate, line amount, billing status, source event title, missing-info flag, and notes.

2026-06-23 20:12 add-on: the local landing page now also includes an inline sample-output preview table, so once pushed the page itself makes the €49 deliverable concrete even if a prospect does not download the CSV. Until GitHub Pages is updated, the public CSV URL still 404s and outreach should not claim the sample download is live.

## Approval-ready batch artifact

2026-06-22 add-on: see `first_outreach_batch_request.md` for the exact no-send 10-prospect approval request, source queue, qualification checklist, email copy candidate, first-reply questions, and success/kill signals. It also records the current deployment caveat: the local sample ledger is committed but the public sample URL 404s until the repo can be pushed/deployed.

## First paid request script

If a prospect says yes:

> Great — the paid launch offer is €49 for one redacted month. You can remove private notes and keep only date/time/title/client hints. I’ll return an invoice-ready CSV and a reusable mapping template. No tax/accounting advice; this is just the session ledger between your calendar and your existing invoice process.

Requires Curi approval before sending or accepting real calendar/invoice data.
