# Frequency Priors

Ranked by distinct recorded incidents across four months in one live system
(Apr 3 – Jul 21, 2026).

| Rank | Root cause family | Incidents |
|---|---|---|
| 1 | Request-body / merge-field integrity | **8** |
| 2 | Stale IDs and keys carried inside internal documents | 5 |
| 3 | Voice quality and prompt hygiene | 4 |
| 4 | Notification recipient / template misconfiguration | 3 |
| 5 | Workflow settings silently removing contacts | 2 confirmed + 2 suspected |
| 6 | Voice-platform credential and tool failures | 2 |

---

## The single most-repeated cause

**Something wrong inside the webhook request body. Eight incidents. Nothing else is
close.**

### Why it dominates

The request body is the only component in the system with **no validation, no
execution log, and no alert.**

- **No validation.** Nothing checks that the variable block is present, that a field
  key resolves to a value, that a merge field survived the editor as a merge field
  rather than a hyperlink, or that a phone number is in E.164.
- **No execution log.** The body itself is not recorded anywhere the operator
  routinely looks. The step is logged; its contents are not.
- **No alert.** A gutted body produces no error, no notification, and no red status —
  in the CRM or downstream.

It reports as executed whether it is perfect or gutted. **It fails green.**

Every other family in this table has at least one surface that tells the truth: a red
step, a "Removed by" line, an empty voice log, a missing email. The request body has
none. That is the whole reason it sits at rank 1 — not because it breaks more often
than everything else, but because nothing catches it when it does.

---

## How priors are used

Priors order which candidates get checked first. They never decide a diagnosis.

A cause with eight recorded incidents and a cause with two are separated by evidence,
not by frequency — see `reference/evidence-hierarchy.md`. When the evidence cannot
separate two candidates, the more frequent one does not win by default; the output is
Form C, naming the evidence that would separate them (rules.md, Rule 3).
