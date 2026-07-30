# Incident Response Playbook — Cyber Insurance & Legal Notification Package

> **Template — plug and play.** This is a *conditional* artifact — not
> every incident triggers it. Whether it's used, and how much of it gets
> sent, is a severity- and Legal-gated decision, not an automatic
> post-incident step. Nothing in this document leaves the organization
> without Legal/Privacy Liaison review and sign-off — this exists to
> organize what *might* need to go out, not to authorize sending it.

---

## 1. Trigger Determination

| Severity (final, per Section 2.6) | Insurance notification | Basis |
|---|---|---|
| SEV1 | **Required** — notify per policy terms | Confirmed privileged compromise / broad scope almost always meets a policy's notification threshold; delay risks coverage disputes |
| SEV2 | **Likely required** — confirm against specific policy language | Confirmed compromise with contained scope; check policy for a materiality/dollar threshold that might apply |
| SEV3 | **Case-by-case, Legal decides** | Investigated, not yet confirmed as compromise, or confirmed but low-impact — often below a policy's reporting threshold, but Legal makes the call, not this table |
| SEV4 | **Not typically required** | Policy violation / low-risk finding, no compromise indication |

**Do not wait for final severity to begin drafting this document if SEV1/
SEV2 is provisionally assigned** — per Section 1.6's assignment principle
(assign to worst plausible scope, downgrade only as facts narrow), begin
this package early and hold it for Legal review rather than starting from
scratch once everything is confirmed. Many policies have a notification
window (commonly 24–72 hours, but **confirm against the actual policy** —
do not assume) that starts running before your own investigation is done.

**This section itself is informational, not a substitute for actually
reading the current policy.** Policy terms vary; treat the table above as
a starting heuristic, not a rule that overrides the specific contract
language.

---

## 2. Case & Policy Reference

| Field | Value |
|---|---|
| Case / Ticket # | `[ ]` |
| Cyber insurance carrier | `[ ]` |
| Policy number | `[ ]` |
| Policy notification deadline (from policy terms) | `[ ]` |
| Insurance POC (name, contact) | `[ ]` |
| Outside breach counsel engaged? | `[Yes/No — if yes, name/firm]` |
| Legal reviewed this package before send? | `[ ]` — **required**, not optional |
| Document Revision | `[e.g. Rev 1.0]` — updated by `[name]` on `[date]` |

---

## 3. Incident Summary for Insurance/Legal Audience

> **Tone note — this is deliberately different from the internal
> Executive Summary.** Internal summaries can be candid and exploratory.
> This summary is factual, conservative, and reviewed for anything that
> could be read as an admission of fault or a speculative causal claim
> not yet fully confirmed. Legal reviews this section specifically for
> language, not just for accuracy.

`[INSERT — factual account: what occurred, when discovered, current
investigation status, containment/remediation status. Avoid speculative
root-cause language unless Legal has confirmed it's appropriate to state
as fact rather than "under investigation."]`

**Root Cause (as cleared for external sharing by Legal):**
`[INSERT, or explicitly state "Under investigation — will be provided in
a supplemental report" if Legal has not cleared this for disclosure yet.
This field is intentionally separate from the summary above — do not
fold it back into prose, since whether it's disclosed at all is itself a
Legal decision tracked in Section 4 below, and a standalone field makes
that decision visible rather than implicit.]`

---

## 4. Scope of Information Being Shared

*Not everything in the post-incident report or investigation worksheet
necessarily gets sent to the insurer — this section documents what's
being disclosed and, just as importantly, what's being deliberately held
back pending further review, and why.*

| Item | Included in this package? | Reasoning |
|---|---|---|
| Incident summary (Section 3 above) | Yes | Required for claim process |
| Confirmed affected system count/scope | `[Yes/No]` | |
| Full IOC list | `[Yes/No]` | Often not required at initial notification; may follow in a supplemental report |
| Raw forensic evidence / images | `[Yes/No — typically No initially]` | Usually withheld pending counsel guidance; premature sharing can complicate privilege |
| Root cause (Section 2 of post-incident report) | `[Yes/No]` | May be withheld if still confirming, to avoid a premature causal statement |
| Financial/business impact estimate | `[Yes/No]` | Often required for the claim itself, distinct from the technical notification |

---

## 5. Privilege & Work-Product Considerations

- If outside breach counsel has been engaged (Section 1.3), confirm
  whether the investigation itself is being conducted under attorney
  work-product protection — this affects what can be shared externally
  and how findings should be phrased.
- Legal determines whether this document itself, or the underlying
  post-incident report, should be labeled/routed as privileged
  communication or attorney work product before any distribution,
  internal or external.
- This section is a flag to have that conversation, not a determination —
  Legal makes this call, not the Incident Commander or Technical Lead.

---

## 6. Notification Log

| Date/Time Sent | Recipient | Method | Sent By | Legal Sign-Off Confirmed |
|---|---|---|---|---|
| | | | | |

*Mirrors the investigation worksheet's Notification Procedure section —
this is the insurance/legal-specific instance of that same discipline,
not a separate tracking system.*

---

## 7. Sign-Off

| Role | Name | Signature | Date |
|---|---|---|---|
| Legal/Privacy Liaison (review & approval) | | | |
| Incident Commander | | | |
| Executive Sponsor (if required by policy/materiality) | | | |
