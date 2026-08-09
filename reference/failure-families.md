# Failure Families

The three symptom families in the source record. Each family is one visible symptom
with multiple documented root causes. The symptom never identifies the cause, and in
most cases the platform reports everything as working.

**Labels used below and in every diagnosis (rules.md, Rule 7):**

- `[confirmed pattern]` — confirmed or documented in the source record.
- `[hypothesis pattern]` — hypothesized in the source record, never verified.
  CONFIDENCE cannot be "high" on a hypothesis pattern alone.

**Green column:** ⚠️ GREEN means the platform reports this step as executed/working
even while the failure is occurring. These causes are invisible from status screens.

---

## Family 1 — "Form submitted, the receptionist never called"

Eight root causes.

| # | Root cause | What the platform shows | Green? | Label |
|---|---|---|---|---|
| 1 | Stop-on-Response ON and the lead replied to the confirmation SMS | Contact **removed** — visible only as a "Removed by" line in the execution log | — | [confirmed pattern] |
| 2 | Workflow left in Draft after an edit | Workflow never runs | — | [hypothesis pattern] |
| 3 | Allow Re-entry OFF with a reused contact | Contact never enters the workflow | — | [hypothesis pattern] |
| 4 | Standard webhook sends the full contact record → 400 rejection | Step fails red | — | [confirmed pattern] |
| 5 | Phone not in E.164 format | Step may show executed | ⚠️ GREEN | [confirmed pattern] |
| 6 | Voice assistant not published after an edit | Step executed, call never created | ⚠️ GREEN | [hypothesis pattern] |
| 7 | Voice platform 401 / expired key | Step executed, call never created | ⚠️ GREEN | [hypothesis pattern] |
| 8 | Voice platform wallet at zero — fails silently | Step executed, call never created | ⚠️ GREEN | [confirmed pattern] |

**Why this family is expensive:** causes 5–8 all produce a green executed step. They
are indistinguishable from inside the CRM.

**The fork that splits the space:**

1. Is there a "Removed by" entry in the execution log? → cause 1
2. Did the contact enter the workflow at all? → causes 2 or 3
3. Is the webhook step red? → causes 4 or 5
4. Webhook green but voice-platform logs **empty**? → causes 6, 7, or 8

---

## Family 2 — "She called, but didn't know who she was talking to"

Four root causes. **All four show green everywhere.**

| # | Root cause | Where it lives | Green? | Label |
|---|---|---|---|---|
| 1 | The variable-values block missing from the request body entirely | CRM webhook body | ⚠️ GREEN | [hypothesis pattern] |
| 2 | The voice agent's prompt lost its "what you already know" block | Voice platform | ⚠️ GREEN | [hypothesis pattern] |
| 3 | Wrong field key — resolves to empty string, no error | CRM webhook body | ⚠️ GREEN | [hypothesis pattern] |
| 4 | Merge field auto-converted into a hyperlink by the editor | CRM webhook body | ⚠️ GREEN | [hypothesis pattern] |

**This is the worst look-alike in the system.** The webhook fires. The call connects.
The agent talks. Everything is green in both platforms. The only evidence of failure
is what a human heard on the phone.

**All four are hypotheses.** The source record lists them as four ranked candidates
for a recurring incident and records no confirmed answer. This is one of the two
unresolved incidents named in `LIMITS.md`. Nothing in this family may be presented as
a confirmed pattern.

**Distinguishing check:** read the request body. If all variables are present,
correctly keyed, and none are rendered as links → the fault is in the voice prompt
(cause 2), not the CRM (causes 1, 3, 4).

**Recurrence:** this exact failure happened twice in the source record, 11 weeks
apart, with an identical symptom.

---

## Family 3 — "The intake coordinator never got the notification"

Six root causes — one of them is that the failure never happened.

| # | Root cause | Note | Green? | Label |
|---|---|---|---|---|
| 1 | Assigned-user email template empty | Inferred in the record, never verified | — | [hypothesis pattern] |
| 2 | Wrong notification object edited — unconfirmed vs. confirmed booking | Documented wrong turn | — | [confirmed pattern] |
| 3 | Public send-email action used instead of internal notification → **it goes to the lead** | Worse than silence | — | [hypothesis pattern] |
| 4 | Recipient list silently empty — step still logs executed | Invisible in logs | ⚠️ GREEN | [hypothesis pattern] |
| 5 | Branch step placed above the step that stamps the field it reads | Documented | — | [confirmed pattern] |
| 6 | **Nothing was broken** — it was an email and they were checking for an SMS | Documented false positive | — | [confirmed pattern] |

**Cause 6 matters as much as the real ones.** One documented incident in this family
had a symptom that did not exist. A diagnosis of "nothing is broken — the expectation
was wrong" is Form B in rules.md, and it is held to the same evidence standard as any
other cause.
