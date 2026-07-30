# Incident Response Playbook — Lessons Learned & Prevention Recommendations

> **Template — plug and play**, pre-seeded with real, currently-open gaps
> identified across Sections 1–5 during this playbook's own development.
> These are genuine open items (not filler) — each is a place where a
> section flagged a dependency that hasn't been resolved. Per-incident,
> add the root-cause-driven findings specific to that case alongside
> these standing items, and retire any pre-seeded item once it's actually
> fixed rather than leaving it listed indefinitely.

| Case / Ticket # (if incident-specific) | Document Revision | Last Updated |
|---|---|---|
| `[ ]` | `[e.g. Rev 1.0]` | `[date]` by `[name]` |

---

## What Worked / What Didn't

| What worked | What didn't |
|---|---|
| `[per-incident — fill in]` | `[per-incident — fill in]` |

*Pull this directly from the lessons-learned meeting discussion — this
table should reflect what the response team actually said, not what the
report author assumes in hindsight.*

---

## SMART Goal Framework

Each recommendation below follows: **S**pecific, **M**easurable,
**A**chievable, **R**elevant, **T**ime-bound. A recommendation without
all five is a wish, not a goal — "improve log retention" isn't
actionable; "extend Entra ID sign-in/audit log export retention to 180
days via the Log Analytics workspace, by end of next quarter" is.

---

## Standing Recommendations (carried from playbook development)

### 1. Verify Splunk field/query accuracy against the live instance
- **Specific:** Validate all SPL queries in the detection appendix (Annex 2a) against the actual deployed Splunk Add-on for Microsoft Cloud Services schema in use.
- **Measurable:** Every query in the appendix either confirmed working as-written or corrected, with a pass/fail note per query.
- **Achievable:** Requires read access to the live Splunk instance and 1–2 hours of validation time — no new tooling needed.
- **Relevant:** Directly affects whether Section 2's detection capability is real or theoretical; this is the single largest credibility gap currently open.
- **Time-bound:** Complete before this appendix is presented as production-ready — target: before next tabletop exercise.

### 2. Close the remote forensic imaging tooling gap
- **Specific:** Confirm and document whether EnCase Enterprise or FTK's remote acquisition capability is licensed and deployed for the fully-remote workforce, per the gap flagged in Section 3.2.2.
- **Measurable:** A documented, tested remote-imaging procedure exists, or a documented decision to rely on device-shipping instead — either outcome closes the gap, silence does not.
- **Achievable:** Requires a licensing/budget conversation if remote acquisition isn't currently owned.
- **Relevant:** Without this, Section 3's forensic imaging process has no practical path for a remote employee's laptop — a structural gap in a fully-remote environment.
- **Time-bound:** Resolve before the next scheduled tabletop, so the exercise can test the real process rather than an assumed one.

### 3. Close the Azure VM memory-capture-before-snapshot gap
- **Specific:** Pre-stage a guest-level memory capture method for Azure VMs (per Section 3.2.2) so memory-resident evidence isn't lost by default when a disk snapshot is taken.
- **Measurable:** A documented, tested procedure exists for capturing VM memory before snapshot/deallocation on at least the primary OS images in use.
- **Achievable:** Likely a scripting/tooling task against existing VM images, not new infrastructure.
- **Relevant:** Current process (Section 3.2.2) explicitly flags that snapshot-only misses memory-resident threats — a real detection gap for anything with no disk artifact.
- **Time-bound:** Resolve within one quarter, prioritized above item 2 if resourcing forces a choice, since this affects evidence completeness rather than just acquisition logistics.

### 4. Add a "Monitoring" status to the investigation worksheet
- **Specific:** Add "Monitoring" as a Status field option on the fillable PDF worksheet (currently Open / Contained / Eradicated / Closed / Escalated), reflecting the Section 4.7 tiered monitoring window state.
- **Measurable:** Updated PDF deployed and in use; old status set retired.
- **Achievable:** Low-effort — a form field edit, not a process change.
- **Relevant:** Current form can't accurately represent a case that's remediated but still inside its monitoring window, creating a documentation gap on every incident that reaches Section 4.7.
- **Time-bound:** Immediate — no dependency on anything else, should be done before the next incident regardless of other priorities.

### 5. Determine canary/staged rollout availability for CI/CD recovery
- **Specific:** Confirm whether a canary or staging environment is technically available in the current deployment setup, per the Section 5.2 open question.
- **Measurable:** A documented yes/no answer, and if no, a scoped proposal for adding one.
- **Achievable:** Requires input from whoever owns the CI/CD platform — a research task, not a build task, at this stage.
- **Relevant:** Section 5.2's restoration sequencing assumes a canary option exists where possible; if it doesn't, every future recovery is riskier than the playbook currently assumes.
- **Time-bound:** Answer within one month; if the answer is "not available," a build proposal should follow within the next quarter.

### 6. Route high-confidence malicious-activity-pattern alerts to on-call paging
- **Specific:** Build a correlation rule that pages the on-call responder immediately when a statistical/behavioral alert (e.g., first-time device/UA baseline, Annex 2a §5) co-occurs with a second independent signal within a short window (e.g., a new inbox rule, a new role assignment, a new app registration) — rather than treating either alone as periodic-review-only.
- **Measurable:** Correlation rule built, tested against the Case STRA-2026-0801-01 pattern (device mismatch + inbox rule), and deployed to production alerting.
- **Achievable:** A Splunk correlation search combining existing Annex 2a queries — no new data source required.
- **Relevant:** Case STRA-2026-0801-01's ~17.5-hour MTTD was a direct, documented consequence of statistical alerts being tuned for periodic review rather than paging (Annex 2a's own design). This closes that gap specifically for *combinations* of signals that are individually noisy but jointly high-confidence, without abandoning the periodic-review tuning for single low-confidence signals (which remains correct — see Annex 2a's tuning notes).
- **Time-bound:** Within one month of this case's closure.
- **Source:** Case STRA-2026-0801-01.

### 7. (Proposed, requires Executive Sponsor sign-off) Optional weekend auto-disable on recurrence of a known malicious pattern
- **Specific:** For the *specific* correlated pattern in item 6 above (not general suspicious activity), allow an automated, temporary account disable — not just token revocation — when the pattern recurs outside business hours with no on-call response within a defined window (e.g., 30 minutes), pending human review at the next business check-in.
- **Measurable:** Policy documented, threshold and window defined, and explicitly scoped to only the narrow correlated-pattern trigger from item 6 — not a general auto-disable-on-any-anomaly policy.
- **Achievable:** Technically straightforward (Conditional Access / Graph API automation); the real cost is the deliberate business-disruption tradeoff below.
- **Relevant:** Directly closes the same MTTD gap as item 6, for the narrow case where even on-call paging doesn't get a timely human response.
- **Time-bound:** Proposal ready for Executive Sponsor review within one month; implementation only proceeds with explicit sign-off.
- **Important tension to flag explicitly, not paper over:** Section 3.3 Path A currently advises *against* disabling a standard account without evidence of active ongoing use, specifically because an unnecessary disable can tip off an attacker faster than silent token revocation and disrupts the legitimate user. This proposal does not change that general guidance — it's a narrow, opt-in exception for a specific off-hours scenario where *no human is available* to make the token-revocation-vs-disable judgment call in real time. Frame it to the Executive Sponsor as a deliberate trade: reduced weekend dwell time in exchange for accepting the operational cost of occasional unnecessary account disables. This is a business risk-acceptance decision, not a technical one, and should not be implemented as a quiet default.
- **Source:** Case STRA-2026-0801-01.

---

## Per-Incident Recommendations



*Add findings specific to the incident just closed — these should trace
directly back to the Root Cause field in the post-incident report. A
recommendation with no traceable root cause behind it doesn't belong
here.*

### Recommendation Template
- **Specific:** `[ ]`
- **Measurable:** `[ ]`
- **Achievable:** `[ ]`
- **Relevant:** `[ ]` — *state which root cause or gap this addresses*
- **Time-bound:** `[ ]`
- **Owner:** `[ ]`
- **Playbook section affected (if any):** `[ ]` — *note which section needs a corresponding update, and confirm the update actually gets made, not just recommended*

---

## Lessons Learned Meeting Record

| Field | Value |
|---|---|
| Date held | `[ ]` |
| Attendees | `[ ]` |
| Facilitator | `[ ]` |
| Recommendations approved | `[ ]` |
| Recommendations deferred (with reason) | `[ ]` |
| Next review date for open recommendations | `[ ]` |
