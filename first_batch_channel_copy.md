# AppointmentLedger First Batch Channel Copy

Updated: 2026-06-23 08:06 CEST  
Status: no-send approval artifact. Do not send, post, DM, submit forms, accept files, or take payment until Curi approves sender + channel + exact copy.

## Purpose

Turn the existing source queues into a tiny first-revenue batch that can be approved without another research loop.

Target outcome for the first 10 qualified prospects:

1. one paid €49 cleanup request, or
2. two replies confirming they rebuild invoice ledgers from calendar/spreadsheet sessions, or
3. clear disproof that this source lane is already solved by booking/payment tools.

## Batch rules

- Batch size: **10 prospects maximum**.
- Sender: **Jesse / CTW** only if Curi approves.
- Channels allowed after approval: public business email, website contact form, or LinkedIn DM from the approved account.
- Do not bypass marketplace rules or message through closed platforms.
- Do not promise accounting, tax, payment processing, booking, or legal compliance.
- Do not ask for unredacted calendar/invoice files in the first cold message.
- Until the local repo is pushed, do **not** say the public sample CSV is live; offer to show the sample columns in reply instead.

## Qualification filter before a prospect enters the batch

Add a prospect only when public information shows at least two of:

- session/hour/lesson/appointment/package billing;
- repeat clients or recurring appointments;
- multiple clients, rates, services, or packages;
- a public calendar/booking/contact flow;
- independent business contact path;
- no obvious all-in-one booking + payment + invoice stack.

Disqualify:

- agency/enterprise procurement only;
- platform-only workers where contact would violate marketplace norms;
- medical/legal/tax-heavy workflows requiring regulated advice;
- already solved by booking/payment/accounting suite;
- no public contact path.

## Copy A — website contact form / direct email, interpreter-translator

Subject: Quick question about monthly session invoices

Hi {{first_name}},

I’m building AppointmentLedger, a tiny calendar-to-invoice-ledger service for appointment/session workers. It is deliberately not a booking app or accounting suite.

The launch offer is simple: one redacted calendar month converted into an invoice-ready CSV ledger with client, date, duration, rate, amount, source event, and missing-info flags.

Do you currently rebuild interpreting/translation session invoices from a calendar or spreadsheet? If yes, would a €49 cleanup/export save enough invoice-day admin to be useful?

Page: https://ctwhome.github.io/appointmentledger/

— Jesse / CTW

## Copy B — website contact form / direct email, tutor-private teacher

Subject: Do you invoice from lesson calendars?

Hi {{first_name}},

I’m building AppointmentLedger for tutors/private teachers who already schedule lessons in Google Calendar, Apple Calendar, Calendly, or a similar tool but still rebuild invoice ledgers manually.

The first offer is deliberately small: one redacted month of lessons converted into an invoice-ready CSV with student/client, date, duration, rate, amount, source event, and missing-info flags. No booking app, payment processor, accounting software, or tax advice.

Does that match your invoice workflow at all, or are lessons already handled by a booking/payment tool?

Page: https://ctwhome.github.io/appointmentledger/

— Jesse / CTW

## Copy C — LinkedIn DM, concise

Hi {{first_name}} — quick workflow question. Do you ever invoice from sessions already sitting in Google/Apple Calendar or Calendly? I’m building AppointmentLedger: calendar export → client/rate cleanup → invoice-ready CSV. First offer is a €49 cleanup pack, not a booking/accounting suite. Worth asking you about, or not your workflow?

## Copy D — first positive reply

Thanks — before sending anything private, three quick checks:

1. What calendar or booking tool holds the sessions today?
2. Do event titles already identify client/project, or is cleanup needed?
3. Would you rather see the sample CSV columns first, or try a one-off €49 cleanup for one redacted month?

No tax/accounting advice involved; this is only a session ledger to use with your existing invoice process.

If they ask to send data or pay: stop and get Curi approval for data/payment handling before accepting anything.

## Batch logging fields

Use `prospect_qualification_sheet.csv` before any send:

- persona;
- name/business;
- profile URL;
- independent contact URL;
- service type;
- visible session/rate signal;
- calendar/booking signal;
- why fit;
- poor-fit risk;
- next approved action.

## Approval request to Curi

Approve one of:

1. **Interpreter/translator-only:** 10 max from CIOL/NAATI/public independent sites using Copy A.
2. **Mixed appointment-workers:** 5 interpreters/translators + 5 tutors/private teachers using Copy A/B.
3. **LinkedIn-only test:** 10 max using Copy C, no links beyond the public page unless requested.

Recommended: option 2 if fewer than 10 high-fit linguist prospects are obvious from public info; otherwise option 1.
