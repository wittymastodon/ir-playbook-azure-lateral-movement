# Incident Response Playbook — Stakeholder Communication Templates

> Five phase-specific templates, one per active response phase (no
> separate Preparation-phase email — nothing to report externally yet).
> Each follows your original structure and tone, extended with the fields
> below and a slot for a phase-appropriate executive summary.
>
> **Improvements made to the original draft, and why:**
> - **Subject line added** — during an active SEV1/SEV2, this email needs
>   to be triageable at a glance in a crowded inbox, not opened to
>   discover severity.
> - **Case/ticket number added** — nothing in the original was
>   referenceable; a reply thread with no case number is hard to route or
>   escalate on the recipient's end.
> - **Severity legend line added** — "SEV1" means nothing to a
>   non-technical exec without a one-line translation of what that
>   severity implies for them.
> - **Next update time added** — ties directly to the Section 1.5 cadence
>   commitment (30 min/SEV1, 2 hr/SEV2, daily/extended). Recipients
>   waiting on an update they don't know is coming will escalate
>   sideways; telling them when the next one lands prevents that.
> - **Named point of contact + direct line added** — "IR Coordinator" as
>   a sign-off with no name or phone number is a bottleneck if this is
>   urgent enough to need a same-day meeting, as your draft already
>   implies.
> - **Confidentiality header added** — standard practice for IR comms;
>   flags the email as not-for-forwarding without you having to say it
>   in the body every time.
> - **Phase-specific action language** — your original "the following
>   actions have been completed" line reads identically whether it's the
>   first hour of an incident or the final recovery confirmation. Each
>   template below phrases this appropriately for what's actually true at
>   that phase.
> - **Explicit ask, not just "please reply"** — each template states
>   specifically what's being requested (attend a meeting, approve an
>   action, acknowledge receipt) rather than a generic reply prompt.
> - **Root Cause pulled out as its own labeled field, separate from the
>   Executive Summary** — burying it in prose makes it easy to omit or
>   understate under time pressure. A standalone field forces an explicit
>   "not yet known" rather than a silent gap, and gives Recovery/Closure a
>   clear expectation that it should be answered by then.

---

## Template 1 — Detection & Analysis (Initial Notification)

```
Subject: [SEV{1-4}] Security Incident Detected — {Domain/System} — Case #{CASE-NUMBER}

CONFIDENTIAL — INTERNAL USE ONLY

Good {morning/afternoon/evening},

A SEV{1-4} incident has been identified on {domain/system} as of
{YYYY-MM-DD HH:MM timezone}. This is our initial notification —
investigation is active and details below reflect what's confirmed as of
this message, not a final assessment.

Severity reference: SEV1 = active compromise, ongoing impact. SEV2 =
confirmed, contained. SEV3 = investigating, not yet confirmed. SEV4 =
low-risk finding.

Executive Summary:
{INSERT EXECUTIVE SUMMARY — plain-language: what's known, what's not yet
known, and immediate impact if any}

Root cause: Not yet known — investigation is active. This field will be
completed in a future update once confirmed; do not speculate here.

Actions completed to date:
- {action 1}
- {action 2}

Next update: {date/time — per Section 1.5 cadence for this severity}

A meeting is needed to walk through findings and confirm next steps.
Please reply with your availability, or confirm attendance for
{proposed time} if that works.

Point of Contact: {Name}, {Role} — {phone/direct line}

Respectfully,
{Name}
Incident Response Coordinator
Case #{CASE-NUMBER}
```

---

## Template 2 — Containment

```
Subject: [SEV{1-4}] Containment Update — {Domain/System} — Case #{CASE-NUMBER}

CONFIDENTIAL — INTERNAL USE ONLY

Good {morning/afternoon/evening},

Containment actions are underway/complete for the SEV{1-4} incident on
{domain/system} (Case #{CASE-NUMBER}), first reported {original
notification date/time}.

Executive Summary:
{INSERT EXECUTIVE SUMMARY — what was contained, current exposure status,
any user/system impact from containment actions themselves (e.g. account
disabled, access restricted)}

Root cause: {confirmed root cause, or "still under investigation —
containment does not require root cause confirmation to proceed"}

Actions completed as of {YYYY-MM-DD HH:MM}:
- {containment action 1}
- {containment action 2}

Current status: {Contained / Containment in progress}

Next update: {date/time}

Please reply to confirm receipt, or flag if any of the above containment
actions are impacting business operations on your end so we can factor
that into next steps.

Point of Contact: {Name}, {Role} — {phone/direct line}

Respectfully,
{Name}
Incident Response Coordinator
Case #{CASE-NUMBER}
```

---

## Template 3 — Eradication

```
Subject: [SEV{1-4}] Eradication Update — {Domain/System} — Case #{CASE-NUMBER}

CONFIDENTIAL — INTERNAL USE ONLY

Good {morning/afternoon/evening},

Eradication is underway/complete for the SEV{1-4} incident on
{domain/system} (Case #{CASE-NUMBER}).

Executive Summary:
{INSERT EXECUTIVE SUMMARY — root cause if known, what's being removed/
remediated, and realistic timeline to recovery}

Actions completed as of {YYYY-MM-DD HH:MM}:
- {eradication action 1}
- {eradication action 2}

Root cause: {confirmed root cause, or "still under investigation —
containment remains in place while this is confirmed"}

Next update: {date/time}

A meeting is recommended to review root cause and the recovery plan
before systems return to production. Please reply with availability.

Point of Contact: {Name}, {Role} — {phone/direct line}

Respectfully,
{Name}
Incident Response Coordinator
Case #{CASE-NUMBER}
```

---

## Template 4 — Recovery

```
Subject: [SEV{1-4}] Recovery Update — {Domain/System} — Case #{CASE-NUMBER}

CONFIDENTIAL — INTERNAL USE ONLY

Good {morning/afternoon/evening},

Systems affected by the SEV{1-4} incident on {domain/system} (Case
#{CASE-NUMBER}) are being returned to production. Note: recovery entering
a monitoring period is not the same as the case being closed — see
below.

Executive Summary:
{INSERT EXECUTIVE SUMMARY — what's back in production, what's still being
monitored, and any residual risk or user-facing changes (e.g. forced
password reset, new MFA requirement)}

Root cause: {should be confirmed by this phase — state it plainly here,
since recovery decisions in Section 5.1 depend on it being known, not
still pending}

Actions completed as of {YYYY-MM-DD HH:MM}:
- {recovery action 1}
- {recovery action 2}

Monitoring status: this incident enters a {1 week / 1 month / 1 quarter}
heightened monitoring window per severity. Status will remain
"Monitoring" rather than "Closed" until that window completes.

Next update: {date/time, or "at next monitoring checkpoint, {date}"}

Please reply to confirm receipt. If any restored system is behaving
unexpectedly, contact us immediately rather than waiting for the next
scheduled update.

Point of Contact: {Name}, {Role} — {phone/direct line}

Respectfully,
{Name}
Incident Response Coordinator
Case #{CASE-NUMBER}
```

---

## Template 5 — Post-Incident / Closure

```
Subject: [SEV{1-4}] Incident Closed — {Domain/System} — Case #{CASE-NUMBER}

CONFIDENTIAL — INTERNAL USE ONLY

Good {morning/afternoon/evening},

The SEV{1-4} incident on {domain/system} (Case #{CASE-NUMBER}), first
reported {original notification date}, is now closed. The heightened
monitoring window completed on {date} with no recurrence.

Executive Summary:
{INSERT EXECUTIVE SUMMARY — full-lifecycle summary: what happened, root
cause, what was done, and what's changed going forward to prevent
recurrence}

Root cause: {state plainly — this is the final, confirmed version and
should match the post-incident report's Root Cause section verbatim}

Key metrics:
- Time to Detect: {value}
- Time to Contain: {value}
- Time to Recover: {value}

A lessons-learned review has been completed / is scheduled for {date}. A
full post-incident report is available on request.

Please reply to confirm receipt. No further action is required unless
you have questions on the summary above.

Point of Contact: {Name}, {Role} — {phone/direct line}

Respectfully,
{Name}
Incident Response Coordinator
Case #{CASE-NUMBER}
```

---

## Usage notes
- The **Executive Summary** insert in every template should be 3–5
  sentences, plain language, no jargon — written for someone who wasn't
  in the technical trenches. Pull it from the investigation worksheet's
  own Executive Summary field rather than drafting it fresh each time;
  they should already be saying the same thing.
- Severity in the subject line should match whatever is currently
  assigned in Section 2.6/the worksheet — if severity changes between
  updates (downgraded per Section 2.6's "narrows, never on a timer"
  principle), the next email's subject line should reflect that change
  explicitly, not silently.
- These are internal-facing by default. Any customer-facing or
  regulator-facing version needs Legal/Communications Lead sign-off per
  Section 1.3/3.1 before sending — do not adapt these templates for
  external use without that review.
