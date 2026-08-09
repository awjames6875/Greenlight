# Limits

What Greenlight cannot do, and what it does not know. This file is part of the build,
not a disclaimer attached to it.

---

## 1. No third party has used this yet

Greenlight has been built and tested by one operator against one system. It has never
been run by someone else, on their case files, in their words.

Everything in this repo is therefore untested against the thing it will actually
encounter: a stranger's description of a failure, written without knowing what
evidence matters.

Cold-test results ship in full when they exist, **including misses.** No case is
re-run to get a better answer.

---

## 2. Two incidents in the source record have no confirmed root cause

The four-month record behind `reference/` is not a record of four months of solved
problems. Two incidents were never resolved.

One of them lists four ranked hypotheses and no recorded answer — that incident is
Family 2 in `reference/failure-families.md`, "she called, but didn't know who she was
talking to." All four of its candidate causes are labeled `[hypothesis pattern]` for
that reason, and Greenlight is not permitted to present any of them as confirmed.

This is why the confirmed/hypothesis labels exist at all. In the source documents,
unlabeled guesses were re-inherited as facts by later documents — a hypothesis
written down in April was being cited as a known cause by June. That is itself one of
the failure modes this build exists to prevent, so it would be a poor build that
repeated it.

---

## 3. The priors come from one operator's system

The frequency ranking in `reference/priors.md` describes one live GoHighLevel +
voice-AI deployment over four months. It is not an industry baseline.

A different CRM tenant, a different voice platform, or a different workflow
configuration will have a different distribution. Settings that never fired here may
be the most common cause somewhere else; the request-body dominance that defines
rank 1 here depends on this particular integration's lack of validation.

The *failure families* and the *evidence hierarchy* are likely to transfer further
than the priors do — they describe how these platforms report status, not how often
one operator hit each cause. But none of it has been verified on a second system.

Where the priors do not transfer, the evidence rules still hold: priors order what
gets checked, evidence decides (`reference/evidence-hierarchy.md`).
