# Evidence Hierarchy

What counts as evidence in this system, in priority order — and what looks like
evidence but is not.

When a lower source conflicts with a higher one, the higher one wins. When a green
status conflicts with any decisive source, the decisive source wins, always
(rules.md, Rule 6).

---

## The four decisive sources

### 1. The workflow execution log — specifically the "Removed by" line

The only surface in the entire CRM that reveals workflow-level removal of a contact.

A contact removed mid-workflow leaves every prior step green and every later step
simply absent. Without this line, that pattern is indistinguishable from a workflow
that ran to completion. Nothing else in the CRM exposes it.

Its absence is evidence too: no "Removed by" entry rules out removal as a cause.

### 2. Presence or absence of entries in the voice-platform log

**Empty** means the failure is upstream, in the CRM.
**Populated** means the failure is downstream, in the voice platform.

This single check splits the failure space in roughly fifteen seconds, which is why
it is the evidence gate in rules.md, Rule 2 — a case file that does not state it
cannot be diagnosed at all.

Note what this source is: the presence or absence of entries, not their contents. A
populated log with a normal-looking call is still decisive for *where* the failure
lives, even when it says nothing about what went wrong inside the call.

### 3. The webhook request body, read character by character

For the largest failure family — request-body and merge-field integrity — this is the
only evidence that exists anywhere.

Read it literally: is the variable block present, is every key spelled and cased
correctly, is every value populated rather than an empty string, is the phone in
E.164, has any merge field been auto-converted into a hyperlink by the editor. A
wrong key produces an empty string and no error. A body that has been gutted still
returns a green step.

"The webhook is configured correctly" is not this source. The captured body is.

### 4. A real captured event payload

Ends field-name guessing permanently.

Field names inferred from documentation, from the UI, or from an earlier internal
document are the mechanism behind rank 2 in `priors.md` — stale IDs and keys carried
inside internal documents, re-inherited as facts. One captured payload replaces all
of that with the names the system actually sends.

---

## What is noise — and why it misleads

| Noise | Why it lies |
|---|---|
| **"Executed" status on any step** | The single most misleading signal in the system. A webhook shows executed with a gutted body. A notification shows executed with an empty recipient list. **Executed is not success.** |
| High run counts in the execution log | The voice platform fires 7+ events per call. Alarming, expected, meaningless. |
| Contact-record tag screenshots | Confirm the outcome. Almost never name the cause. |
| Account balance checks | Ruled out once in the source record. Never decisive on their own. |
| The reported symptom itself | One documented incident had a symptom that did not exist. The report is the thing being tested, not evidence for it. |

---

## Why "Executed" is never proof

It is worth stating separately, because it is the failure mode the rest of this file
exists to route around.

"Executed" means the platform reached the step and dispatched it. It does not mean
the step did what it was configured to do, and it does not mean the receiving system
accepted it. Between those two facts sit most of the documented causes in
`reference/failure-families.md`:

- A webhook step reports executed with the variable block missing entirely.
- A webhook step reports executed with a field key that resolves to an empty string.
- A notification step reports executed with a silently empty recipient list.
- A voice-platform handoff reports executed while the wallet is at zero and no call
  is ever created.

In each case the green status is not a false reading of a broken step — it is an
accurate reading of the wrong thing. The step did execute. The outcome still did not
happen.

Reasoning that treats a green status as decisive is invalid, no matter how many green
steps are stacked. Green is a claim. The four sources above are how the claim gets
tested.
