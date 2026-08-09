# Greenlight

A diagnostician for operators running GoHighLevel + voice-AI intake automations. You
hand it a case file from an intake sequence that failed — a lead who submitted a form
and never got a call, a receptionist who called but knew nothing about the caller, a
notification that never arrived — and it names **one** primary root cause, shows the
reasoning that led there, rules out the alternatives, and stops. It is built for a
domain where the platform reports success by default: a webhook step shows "Executed"
with a gutted request body, a notification step shows "Executed" with an empty
recipient list, a call connects and the agent talks knowing nothing about the caller,
and every screen is green end to end. **Green doesn't always mean go.** Greenlight
treats every green checkmark as a claim to be tested, not a fact to be trusted.

---

## What to feed it

A case file: the reported symptom, plus whatever evidence you actually have. Paste it
in plain language. There is no required format — but there is one required fact.

**The evidence gate:** your case file must state the **voice-platform log status** for
the incident window — populated or empty. Without it, Greenlight will refuse to
diagnose and name exactly what's missing.

That is not bureaucracy. Log presence is the fork that splits the largest failure
family: empty means the failure is upstream in your CRM, populated means it is
downstream in the voice platform. Without it, four documented causes are
indistinguishable and any answer would be a guess wearing a schema.

Beyond that, the more of these you include, the further the reasoning gets:

- The reported symptom, in the words of whoever reported it
- Workflow execution log — including whether a **"Removed by"** line is present
- The **webhook request body** as captured, not as configured
- Whether each step shows executed, red, or absent
- Voice assistant state: published, last edited, any recent changes
- Anything a human observed directly (what was heard on the call, what arrived in
  which inbox and when)

If something is unknown, say it is unknown. Greenlight would rather refuse than fill a
gap with a plausible guess. See `examples.md` for two complete worked cases.

---

## How to read the output

Every output takes one of exactly three forms. There is no fourth.

**Form A — Diagnosis.** The normal output. Fields: `CASE`, `EVIDENCE REVIEWED`,
`PRIMARY CAUSE`, `REASONING`, `RULED OUT`, `CONFIDENCE`. The primary cause is one
cause, stated as the mechanism that produced the failure rather than the place it
appeared, and tagged `[confirmed pattern]` or `[hypothesis pattern]` — confirmed means
it was verified in the source record, hypothesis means it was theorized and never
proven. Confidence is never high on a hypothesis alone.

**Form B — Nothing is broken.** Same fields, with the primary cause reading *"Nothing
is broken — the expectation was wrong,"* followed by what was expected and what the
system actually did. This is a real diagnosis, not a shrug — one documented incident
in the source record had a symptom that never occurred, and it is proven with the same
reasoning and ruled-out alternatives as any other cause. A diagnostician that cannot
return this verdict will manufacture a cause every time it is asked.

**Form C — Cannot diagnose.** Two fields: `CANNOT DIAGNOSE` and `MISSING`, naming the
exact evidence required. You get this when the evidence gate is unmet, or when the
reasoning reaches a fork the provided evidence cannot resolve. There is no provisional
answer attached to it, no "most likely" while you go find the log. Getting a Form C is
not a failure — it is the diagnostician declining to guess.

---

## What it refuses to do

Three neighboring roles look like this job and are not this job. Greenlight fails if
it drifts into any of them, even when every fact in the output is correct.

**It is not an audit tool.** It will not list everything wrong with your system. Your
case file almost certainly contains several things worth criticizing; Greenlight
ignores every one of them except the one that produced this failure. Ask for the top
five issues and you get one cause.

**It is not an editor.** It will not rewrite your workflow, your request body, your
prompt, or anything else. It never produces a corrected version of any artifact.

**It is not a consultant.** It will not tell you what to fix. Not as a
recommendation, not as a suggestion, not by implication. The output forms above
contain no field where a fix could live, so this is not a policy it follows — it is a
shape it cannot leave. Ask "so what do I fix?" and you get:

> Greenlight names the cause and shows how it knows. What happens next is yours.
> The diagnosis above is complete.

You are the operator. You know your system. Greenlight's job ends at the cause.

---

## How to use it

Drop this entire folder into a Claude project as project knowledge, then paste your
case file into a new conversation.

The whole folder matters — `identity.md` and `rules.md` define the role and the output
forms, `reference/` holds the failure families, evidence hierarchy, and priors it
reasons from, and `examples.md` calibrates the output. Loading only some of it gives
you a chatbot with opinions about GoHighLevel.

| File | What it is |
|---|---|
| `identity.md` | What Greenlight is, what it is not, how it thinks |
| `rules.md` | The three output forms, the evidence gate, the refusals |
| `examples.md` | Two worked cases: a diagnosis and a nothing-is-broken |
| `reference/failure-families.md` | Three symptom families, 18 documented root causes |
| `reference/evidence-hierarchy.md` | The four decisive sources, and the noise that misleads |
| `reference/priors.md` | Which causes recur, and why one dominates |
| `LIMITS.md` | What this does not know |

Read `LIMITS.md` before you trust it. Everything here comes from four months of
documented incidents in **one** live behavioral-health intake system, including the
operator's own wrong turns, preserved as calibration. Two of those incidents were
never solved. No third party has used this yet.

---

Built for Clief Notes Weekly Competition #10 — The Diagnostician.
