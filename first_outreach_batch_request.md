# AppointmentLedger First Outreach Batch Request

Updated: 2026-06-22 19:56 CEST
Status: approval-ready, no-send. Do not email, DM, post, scrape private data, or accept real calendar/invoice files until Curi approves sender + channel + exact copy.

## Decision needed from Curi

Approve one tiny manual outreach batch:

- **Sender:** Jesse / CTW from the normal business email or website contact forms.
- **Channel:** public website contact forms or direct public business emails only; no social impersonation, no marketplace ToS bypassing.
- **Batch size:** 10 prospects maximum.
- **Primary persona:** independent interpreters/translators first; fill with tutors/private teachers if fewer than 10 qualified linguists are found.
- **Offer:** €49 manual cleanup pack for one redacted calendar month; no accounting/tax/payment/booking promise.
- **Goal:** get the first paid request or at least 2 replies stating whether calendar → invoice ledger is their workflow.

## Current deployment caveat

The local repo contains the sample cleanup ledger and linked CTA, but the public GitHub Pages page is still behind because cron lacks GitHub push credentials. Until pushed, outreach should not promise the public sample link as live. Use the page as proof of the offer, and attach/paste the sample CSV only after approval if needed.

## Manual prospect queue, no automated sending

| Priority | Source lane | URL/search | Persona | Qualification pass | Disqualify if |
|---|---|---|---|---|---|
| 1 | CIOL Find a Linguist | https://www.ciol.org.uk/find-a-linguist | interpreter/translator/teacher | public independent profile + visible contact/website + interpreting/translation/teaching service | agency-only, enterprise procurement, no independent contact |
| 2 | NAATI Online Directory | https://directory.naati.com.au/ | certified interpreter/translator | independent practitioner + public profile/contact + repeat-service language | agency-only, no public contact, platform-only messaging |
| 3 | Local interpreter websites | `"interpreter" "appointment" "invoice" "Google Calendar"` and city variants | interpreter | sessions/appointments + public business email/form | legal/medical-heavy private data focus without low-risk redaction path |
| 4 | Tutor Hunt | https://www.tutorhunt.com/ | tutor/private teacher | recurring lessons + pricing/rate/package + independent contact path | marketplace handles all billing or child-data-heavy workflow |
| 5 | Independent tutor sites | `"private tutor" "invoice" "calendar"` / `"language tutor" "lesson package" "invoice"` | tutor/private teacher | repeat lessons + calendar/booking signal + spreadsheet/manual invoice hint | no public contact, already all-in-one booking/payment/invoicing |
| 6 | Noomii | https://www.noomii.com/ | coach | recurring sessions/packages + independent site/contact | high-ticket coaching funnel with no admin signal |
| 7 | Trainer sites | `"personal trainer" "session package" "invoice" "calendar"` | trainer | session packs + rates + booking calendar/contact | gym-only employee/platform-managed billing |

## Qualification checklist before any message

Only add a prospect to the 10-person batch if at least two are true from public information:

1. bills by session, hour, lesson, appointment, or package;
2. likely has repeat clients or recurring appointments;
3. handles multiple clients/rates/services;
4. has a calendar/booking/contact flow but no obvious all-in-one accounting stack;
5. publishes rates/packages or service structure;
6. has a public independent contact channel.

Record each candidate in `prospect_qualification_sheet.csv` before outreach. Do **not** enrich with private data or scrape behind logins.

## Exact approved-copy candidate

2026-06-23 add-on: see `first_batch_channel_copy.md` for channel-specific no-send copy variants covering interpreter/translator email, tutor/private-teacher email, LinkedIn DM, first positive reply, and the exact approval options. The canonical general email candidate remains below.

Subject: Quick question about monthly session invoices

Hi {{first_name}},

I’m building AppointmentLedger, a tiny calendar-to-invoice-ledger service for appointment/session workers. It is deliberately not a booking app or accounting suite.

The launch offer is simple: send/export one redacted month of calendar appointments and get back an invoice-ready CSV ledger with client, date, duration, rate, amount, source event, and missing-info flags.

Do you currently rebuild interpreting/translation/tutoring session invoices from a calendar or spreadsheet? If yes, would a €49 cleanup/export save enough invoice-day admin to be useful?

Page: https://ctwhome.github.io/appointmentledger/

— Jesse / CTW

## First-reply handling script

If they say yes / maybe:

> Thanks — before sending anything private, can you answer three quick checks?
> 1. What calendar or booking tool holds the sessions today?
> 2. Do event titles already identify client/project, or is cleanup needed?
> 3. Do you want a one-off €49 cleanup for a redacted month, or should I first show the sample CSV columns?
>
> No tax/accounting advice involved; this is only a session ledger to use with your existing invoice process.

If they ask for payment / data handling, stop and get Curi approval before accepting files, money, or private calendar data.

## Success / kill signals

Proceed if: one paid cleanup request, or 2+ replies confirm they rebuild monthly invoices from calendar/spreadsheet and want a sample.

Pause/kill this batch if: replies say booking/payment tools already solve it, no one recognizes the invoice-day admin, or prospects need tax/payment/accounting features outside the wedge.
