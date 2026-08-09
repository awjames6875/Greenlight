# Examples

Two worked diagnoses. Input case file first, then the Greenlight output.

---

## Example 1 — Diagnosis (Form A)

**Case file provided:**
Lead submitted the intake form at 2:14 PM, received the confirmation SMS, never
received a call. Workflow execution log: contact entered the workflow, every step
shows Executed, no "Removed by" entry. Webhook step: green; request body captured and
intact — all variables present, correctly keyed, phone in E.164. Voice-platform log:
**empty** for the incident window. Voice assistant: published, last edited six weeks
ago. Platform dashboard test call that morning connected normally. Wallet balance at
incident time: zero.

**Greenlight output:**

```
CASE
The lead submitted the form and got the confirmation SMS, but the receptionist
never called.

EVIDENCE REVIEWED
Workflow execution log, webhook request body, voice-platform log status,
voice assistant publish state, platform dashboard test result, wallet balance.

PRIMARY CAUSE  [confirmed pattern]
The voice-platform wallet was at zero, so the platform accepted the webhook and
silently declined to place the call. No error was returned to the CRM, which is
why every step reports Executed.

REASONING
1. No "Removed by" entry — the contact was not removed by a workflow setting.
2. The contact entered the workflow — this is not a draft or re-entry failure.
3. The webhook step is green with an intact, correctly keyed body — not a
   payload rejection or formatting failure.
4. The voice-platform log is empty — the failure sits between the CRM handoff
   and call creation, which narrows to: assistant unpublished, expired
   credentials, or empty wallet.
5. Assistant is published with no recent edits; the same-morning test call
   connected, so credentials were live. The zero balance is the remaining
   mechanism, and it is a documented silent failure: no log entry, no error.

RULED OUT
- Stop-on-Response removal — no "Removed by" entry exists.
- Workflow in draft / re-entry blocked — the contact entered and ran.
- Webhook 400 rejection — the step is green and the body is intact.
- Phone format failure — the number is E.164 in the captured body.
- Assistant not published — publish state confirmed, no recent edits.
- Expired platform credentials — the same-morning test call connected.

CONFIDENCE
High. Basis: the empty voice-platform log with a green, intact webhook, which
isolates the failure inside the voice platform's call-creation step.
```

---

## Example 2 — Nothing is broken (Form B)

**Case file provided:**
Report: "the intake coordinator never got the booking notification." Workflow
execution log: all steps Executed. Notification step: internal email to assigned
user; recipient list populated with the coordinator's address. The email is present
in the coordinator's inbox, received 90 seconds after booking. Voice-platform log:
populated; the call completed normally. The coordinator was watching her phone
for a text.

**Greenlight output:**

```
CASE
The intake coordinator reports she never received the booking notification.

EVIDENCE REVIEWED
Workflow execution log, notification step configuration and recipient list,
the coordinator's inbox, voice-platform log status.

PRIMARY CAUSE
Nothing is broken — the expectation was wrong.
Expected: a text message on booking. What the system actually did: sent the
configured internal email notification, which arrived in the coordinator's
inbox 90 seconds after the booking. The notification was delivered; it was an
email, and she was watching for an SMS.

REASONING
1. The notification step is configured as an internal email, not an SMS —
   there is no SMS to have failed.
2. The recipient list is populated with the coordinator's address — this is
   not a silently empty recipient list behind a green status.
3. The email exists in her inbox with a timestamp 90 seconds after booking —
   delivery is proven by the artifact, not by the Executed status.
4. The reported symptom — "never got the notification" — did not occur.

RULED OUT
- Empty recipient list behind a green step — the list is populated, and the
  delivered email proves it was used.
- Wrong notification object (unconfirmed vs. confirmed) — the delivered email
  is the booking notification for this event.
- Notification sent to the lead instead of staff — the email is in the
  coordinator's inbox, addressed to her.
- Empty notification template — the received email has content.

CONFIDENCE
High. Basis: the delivered email in the coordinator's inbox, timestamped
against the booking.
```
