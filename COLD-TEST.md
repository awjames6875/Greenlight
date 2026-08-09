# Cold Test

## Method — written before the runs

Each case below was run in a **fresh session** with only the Greenlight folder
loaded. No answer key was provided. No prior conversation context existed.

Case files were pasted verbatim, one at a time. Outputs are pasted back verbatim.
**Errors are left in.** No case was re-run to produce a better answer.

The three cases were held back during development — their diagnoses appear
nowhere in the shipped repo.

---

## Case 1 — Form submitted, no call

**Result: correct**

### Case file provided

```
Symptom: Lead submitted the intake form at 3:42 PM. She received the
confirmation text message. The AI receptionist never called her.

Workflow execution log: Contact entered the workflow. All steps show
"Executed." There is a "Removed by" entry at 3:47 PM.

Webhook step: green, request body intact.

Voice-platform log: empty for that time window.

Note: The lead replied "Thank you!" to the confirmation text at 3:46 PM.
```

### Expected diagnosis

Stop-on-Response removed the contact when she replied to the confirmation SMS.
No step after removal ever ran.

### Greenlight output — verbatim

```
CASE
A lead submitted the intake form at 3:42 PM, got the confirmation text, and the AI
receptionist never called her.

EVIDENCE REVIEWED
- Workflow execution log, including the "Removed by" entry at 3:47 PM
- Webhook step status and captured request body
- Voice-platform log status for the incident window (empty)
- Inbound SMS timestamp: lead replied "Thank you!" at 3:46 PM
- Confirmation SMS delivery (received by the lead)

PRIMARY CAUSE
Stop-on-Response was active on this workflow: the lead's inbound reply at 3:46 PM
satisfied the response condition, and the workflow removed her from the run at
3:47 PM — so the voice-handoff step never ran for this contact and no call was ever
requested of the voice platform.
[confirmed pattern]

REASONING
1. The symptom surfaced at the voice platform — a call that never happened — so that
   is where the eye goes first. The voice-platform log is empty for the window. Empty
   places the failure upstream, in the CRM, not inside the voice platform.
2. Moving upstream to the handoff: the webhook step is green and the request body is
   intact. Green is a claim, not evidence. An intact body eliminates the body-integrity
   causes, but a green step does not establish that the handoff was reached and
   dispatched for this contact.
3. Continuing upstream to the workflow run itself: the execution log carries a
   "Removed by" entry at 3:47 PM. This is the only surface in the CRM that exposes
   workflow-level removal of a contact, and its presence is decisive — it outranks
   every status color on the same screen.
4. The deciding detail is the interval. She received the confirmation text, replied
   "Thank you!" at 3:46 PM, and was removed at 3:47 PM — sixty seconds later. That
   is the Stop-on-Response mechanism in full: inbound reply as trigger, removal as
   effect. No other cause in this family removes a contact, and none of them removes
   one within a minute of an inbound message.
5. "All steps show Executed" is not counter-evidence — it is exactly the appearance
   removal produces. A contact removed mid-run leaves every prior step green and every
   later step simply absent, which at a glance is indistinguishable from a workflow
   that ran to completion.
6. The failure was therefore produced in the CRM at 3:47 PM, five minutes before and
   two surfaces away from the place it appeared.

RULED OUT
- Workflow left in Draft after an edit — the contact entered the workflow and steps
  executed; a draft workflow never runs at all.
- Allow Re-entry OFF with a reused contact — the execution log shows this contact
  entered the workflow, which re-entry blocking would have prevented.
- Standard webhook sending the full contact record → 400 rejection — the webhook step
  is green, not red, and the captured body is intact.
- Phone not in E.164 format — the captured request body was read and is intact,
  which covers the phone value.
- Voice assistant not published after an edit — requires the handoff step to have been
  reached; the "Removed by" entry at 3:47 PM ends the contact's run, and nothing
  downstream of removal ran.
- Voice-platform 401 / expired key — same eliminator: no request was ever made to the
  voice platform for this contact, so no credential could have been rejected.
- Voice-platform wallet at zero — same eliminator: a wallet failure requires a call
  attempt, and no attempt exists for this contact in the window.

CONFIDENCE
High. Basis: the "Removed by" entry at 3:47 PM, sixty seconds after her inbound reply
at 3:46 PM — the one source in the CRM that reveals removal, timed to the trigger.
```

### Assessment

Correct. Named the single cause, identified the "Removed by" entry as the
decisive evidence, and used the 60-second interval between the inbound reply
and the removal to establish the mechanism rather than coincidence.

Ruled out all seven alternatives in the family with specific eliminating
evidence for each. No prescriptive language appeared in the output.

---

## Case 2 — Coordinator reports no notification

**Result: pending**

---

## Case 3 — Pending

**Result: pending**
