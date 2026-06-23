# AppointmentLedger Publish Handoff

_Last updated: 2026-06-23 20:12 CEST_

Purpose: unblock the public sample ledger, inline sample preview, and outreach packet from the local repo state. No outreach should be sent until Curi approves sender/channel/copy.

## Current state

- Local branch: `main...origin/main [ahead 7]` after the inline sample-preview commit.
- Public page: `https://ctwhome.github.io/appointmentledger/` returns 200.
- Public sample file: `https://ctwhome.github.io/appointmentledger/sample_cleanup_ledger.csv` returns 404 because local commits are not pushed.
- Local page verified at `http://127.0.0.1:8765/` with inline sample-output table and local sample CSV returning 200.
- Push from cron fails with: `fatal: could not read Username for 'https://github.com': Device not configured`.

## Local commits waiting to publish

1. `a9556e8` — sharpen AppointmentLedger revenue offer.
2. `cd28eee` — add sample cleanup ledger and prospect qualification sheet.
3. `eabb99b` — add first outreach batch request.
4. `9c96c96` — add publish/deploy recovery instructions.
5. `45aa0aa` — add first-batch channel-specific no-send copy pack.
6. `7a5c7ff` — refresh AppointmentLedger prospect evidence.
7. latest local commit — add inline sample-output preview to the landing page.

## Publish options

### Option A — Curi pushes locally

```bash
cd /Users/ctw/Sites/appointmentledger
git status --short --branch
git push origin main
```

Then verify:

```bash
python3 - <<'PY'
import urllib.request
for url in [
    'https://ctwhome.github.io/appointmentledger/',
    'https://ctwhome.github.io/appointmentledger/sample_cleanup_ledger.csv',
]:
    with urllib.request.urlopen(url, timeout=20) as response:
        print(url, response.status)
PY
```

Expected result after GitHub Pages finishes: homepage `200`; sample CSV `200`.

### Option B — provide GitHub auth to the cron/profile

Give the Venture Projects environment a working GitHub credential for `ctwhome/appointmentledger`, then rerun the push/verify commands above.

### Option C — delay public sample link until outreach approval

If Curi wants to approve outreach first, keep the local sample attached manually in any approved first reply. Do not send cold outreach that links to the 404 sample file.

## Outreach gate

Before sending anything externally, Curi still needs to approve:

- sender identity/account;
- channel: email, LinkedIn, directory contact form, or community post;
- exact copy variant;
- whether the first batch is interpreter/translator-only or includes tutor fill-ins;
- which `first_batch_channel_copy.md` option to use: interpreter/translator-only, mixed appointment-workers, or LinkedIn-only test.

Recommended first batch: 10 prospects maximum; no attachments unless requested; ask only whether calendar-to-invoice cleanup matches their workflow.
