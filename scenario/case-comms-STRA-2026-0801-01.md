# Comms Emails — Case STRA-2026-0801-01 (Filled Example)

> Filled from `comms-templates.md`. Recipients per phase are the actual
> key players from `scenario-narrative.md`: Michael Torres (CTO/Executive
> Sponsor) and David Chen (Legal/Privacy Liaison) receive every phase
> update as a standing rule for any SEV1/SEV2; Dana Whitfield is added
> once containment directly affects her (account actions, device
> reimaging); the full response team is added at closure for the
> lessons-learned readout.

---

## Email 1 — Detection & Analysis (sent 2026-08-02 08:40 UTC)

```
Subject: [SEV2] Security Incident Detected — Randstrafe M365/Azure — Case #STRA-2026-0801-01

CONFIDENTIAL — INTERNAL USE ONLY

Good morning,

A SEV2 incident has been identified affecting a Randstrafe user account
as of 2026-08-02 08:20 UTC. This is our initial notification —
investigation is active.

Severity reference: SEV1 = active compromise, ongoing impact. SEV2 =
confirmed, contained. SEV3 = investigating, not yet confirmed. SEV4 =
low-risk finding.

Executive Summary:
A Marketing Coordinator's Microsoft 365 session was compromised via a
phishing-delivered infostealer while she was traveling on approved PTO.
The attacker replayed a stolen session token, created a mailbox
forwarding rule, and accessed a shared storage account. We have
confirmed the scope is limited to this one account and one connected
service credential — no privileged directory roles were touched.

Root cause: Not yet confirmed in full — investigation is active. Initial
indicators point to a phishing-delivered infostealer combined with a
stale, broader-than-needed storage permission on the affected account.

Actions completed to date:
- Detection confirmed via automated behavioral alert, cross-referenced against account audit logs
- Severity assigned: SEV2

Next update: 2026-08-02, within 2 hours (per SEV2 cadence)

A meeting is needed to walk through findings and confirm next steps.
Please reply with your availability, or confirm attendance for 10:00 UTC
today if that works.

Point of Contact: Priya Nandakumar, Incident Commander — [direct line]

Respectfully,
Priya Nandakumar
Incident Response Coordinator
Case #STRA-2026-0801-01
```

**Recipients:** Michael Torres (CTO), David Chen (Legal)

---

## Email 2 — Containment (sent 2026-08-02 09:30 UTC)

```
Subject: [SEV2] Containment Update — Randstrafe M365/Azure — Case #STRA-2026-0801-01

CONFIDENTIAL — INTERNAL USE ONLY

Good morning,

Containment actions are complete for the SEV2 incident on the affected
account (Case #STRA-2026-0801-01), first reported 08:40 UTC today.

Executive Summary:
The compromised account's session was revoked, password reset, and the
malicious mailbox rule removed. A connected CI/CD service credential
found exposed during the attacker's access was also revoked immediately.
The affected employee's laptop is undergoing remote forensic imaging as
a precaution; she has been notified and is cooperating from her current
location. No other accounts were affected — a tenant-wide check has been
completed.

Root cause: Still under investigation — containment does not require
root cause confirmation to proceed.

Actions completed as of 09:20 UTC:
- Session/refresh tokens revoked
- Password reset forced (out-of-band)
- Malicious inbox rule removed
- CI/CD service principal credential revoked
- Tenant-wide scope check completed — no additional accounts affected

Current status: Contained

Next update: 2026-08-04, or sooner if findings warrant

Please reply to confirm receipt, or flag if any of the above containment
actions are impacting business operations on your end.

Point of Contact: Marcus Ito, Technical Lead — [direct line]

Respectfully,
Priya Nandakumar
Incident Response Coordinator
Case #STRA-2026-0801-01
```

**Recipients:** Michael Torres (CTO), David Chen (Legal)

---

## Email 3 — Eradication (sent 2026-08-04 09:00 UTC)

```
Subject: [SEV2] Eradication Update — Randstrafe M365/Azure — Case #STRA-2026-0801-01

CONFIDENTIAL — INTERNAL USE ONLY

Good morning,

Eradication is underway for the SEV2 incident (Case #STRA-2026-0801-01).

Executive Summary:
Root cause is now confirmed: a phishing-delivered infostealer harvested
a session token from the affected employee's browser while her device
sat idle, combined with an over-broad storage permission left over from
a past project that let the attacker reach a shared storage account and
find an exposed CI/CD credential inside it. We are removing the stale
permission, rebuilding the affected CI/CD pipeline chain from clean
sources per our recovery policy, and the employee's laptop will be
re-provisioned once she's back from PTO — in the meantime it remains
isolated with compensating monitoring in place.

Actions completed as of 08-03 – 08-04:
- Over-provisioned storage role removed from the account
- CI/CD pipeline/runner/artifact chain scheduled for full rebuild (not restore) given confirmed credential misuse
- Repository system being rebuilt fresh rather than restored, per policy

Root cause: Phishing-delivered infostealer (session token theft) +
stale over-provisioned storage access enabling the credential exposure
that followed.

Next update: 2026-08-04, end of day

A meeting is recommended to review root cause and the recovery plan
before systems return to production. Please reply with availability.

Point of Contact: Marcus Ito, Technical Lead — [direct line]

Respectfully,
Priya Nandakumar
Incident Response Coordinator
Case #STRA-2026-0801-01
```

**Recipients:** Michael Torres (CTO), David Chen (Legal)

---

## Email 4 — Recovery (sent 2026-08-04 18:15 UTC)

```
Subject: [SEV2] Recovery Update — Randstrafe M365/Azure — Case #STRA-2026-0801-01

CONFIDENTIAL — INTERNAL USE ONLY

Good evening,

Systems affected by the SEV2 incident (Case #STRA-2026-0801-01) have been
returned to production. Note: recovery entering a monitoring period is
not the same as the case being closed — see below.

Executive Summary:
CI/CD pipelines and runners are back in service, restored from
pre-compromise snapshots and validated against our security baseline.
The repository system was rebuilt fresh rather than restored, given the
confirmed credential misuse. The affected employee's account is fully
restored and usable; her laptop remains scheduled for re-provisioning
on her return from PTO on August 10, with interim monitoring in place
until then.

Root cause: Confirmed — phishing-delivered infostealer (session token
theft) combined with a stale, over-broad storage permission.

Actions completed as of 18:00 UTC:
- CI/CD chain rebuild and baseline validation complete
- Systems returned to production

Monitoring status: this incident enters a 30-day heightened monitoring
window per SEV2. Status will remain "Monitoring" rather than "Closed"
until that window completes (target: September 3).

Next update: at the 30-day monitoring checkpoint, or immediately if
anything unexpected occurs before then

Please reply to confirm receipt. If any restored system is behaving
unexpectedly, contact us immediately rather than waiting for the next
scheduled update.

Point of Contact: Priya Nandakumar, Incident Commander — [direct line]

Respectfully,
Priya Nandakumar
Incident Response Coordinator
Case #STRA-2026-0801-01
```

**Recipients:** Michael Torres (CTO), David Chen (Legal), Dana Whitfield (affected employee)

---

## Email 5 — Post-Incident / Closure (sent 2026-09-03 10:00 UTC)

```
Subject: [SEV2] Incident Closed — Randstrafe M365/Azure — Case #STRA-2026-0801-01

CONFIDENTIAL — INTERNAL USE ONLY

Good morning,

The SEV2 incident (Case #STRA-2026-0801-01), first reported 2026-08-02, is
now closed. The 30-day heightened monitoring window completed on
September 3 with no recurrence.

Executive Summary:
A phishing-delivered infostealer compromised a marketing employee's
Microsoft 365 session while she was traveling, stealing an authenticated
session token that was replayed to access her mailbox and a shared
storage account. There, the attacker found and used an exposed CI/CD
credential. All affected identity, storage, and CI/CD components were
contained, remediated, and rebuilt per policy. No privileged directory
roles were ever compromised, and no other accounts were affected.

Root cause: Phishing-delivered infostealer harvesting a browser session
token, combined with a stale over-provisioned storage permission that
let the compromise reach an exposed CI/CD credential.

Key metrics:
- Time to Detect: ~17h 33m
- Time to Contain: ~1h
- Time to Recover: ~56h 40m

A lessons-learned review has been completed. Two standing process
improvements resulted: routing high-confidence malicious-activity alerts
to on-call paging rather than periodic dashboard review, and a proposed
optional weekend auto-disable policy pending executive sign-off given
its business-disruption tradeoff. A full post-incident report is
available on request.

Please reply to confirm receipt. No further action is required unless
you have questions on the summary above.

Point of Contact: Priya Nandakumar, Incident Commander — [direct line]

Respectfully,
Priya Nandakumar
Incident Response Coordinator
Case #STRA-2026-0801-01
```

**Recipients:** Michael Torres (CTO), David Chen (Legal), full response team (Priya Nandakumar, Marcus Ito, Renata Alvarez, Jordan Blake), Dana Whitfield
