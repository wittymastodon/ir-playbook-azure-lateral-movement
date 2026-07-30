# Incident Timeline (Finalized) — Case STRA-2026-0801-01

> Presentation-ready version of `scenario-timeline-STRA-2026-0801-01.md`
> (the working timeline). Blank reusable template: `incident-timeline-final.md`.

**Case #:** STRA-2026-0801-01 | **Severity:** SEV2 | **Org:** Randstrafe Software Inc.
**Document Revision:** Rev 1.0 | **Last Updated:** 2026-08-05 by J. Blake

---

## Key / Legend

| Symbol / Abbreviation | Meaning |
|---|---|
| 🔴 **ATK** | Attacker action |
| 🔵 **RSP** | Responder action |
| ⚪ **SYS** | Automated system/tooling action |
| **P1–P5** | Phase: P1 = Detection & Analysis, P2 = Containment, P3 = Eradication, P4 = Recovery, P5 = Post-Incident |
| ✉ | Stakeholder notification sent — see Notification Log |
| ⏱ | Metric boundary marker |

All timestamps UTC.

---

## Timeline

| # | Timestamp (UTC) | Phase | Actor | Event | Evidence ID | Flags |
|---|---|---|---|---|---|---|
| 1 | 08-01 09:14 | P1 | 🔵 RSP* | Dana's legitimate sign-in from Lisbon flags atypical-travel risk | EVD-001 | |
| 2 | 08-01 09:20 | P1 | 🔵 RSP | False-positive determination logged (approved PTO) | EVD-001 | |
| 3 | 08-01 14:12 | P1 | 🔴 ATK | Phishing email delivered | EVD-002 | |
| 4 | 08-01 14:47 | P1 | 🔴 ATK | Infostealer executed, session-token harvesting begins | EVD-002/003 | ⏱ MTTD start |
| 5 | 08-01 15:19 | P1 | 🔴 ATK | Stolen session token replayed from attacker infrastructure | EVD-001 | |
| 6 | 08-01 15:31 | P1 | 🔴 ATK | Malicious inbox forwarding rule created | EVD-005 | |
| 7 | 08-01 15:40–16:00 | P1 | 🔴 ATK | Storage account accessed, CI/CD secret discovered and used | EVD-006/007/008 | |
| 8 | 08-01 16:05 | P1 | ⚪ SYS | Statistical baseline alert fires (queued for weekend review) | EVD-001 | |
| 9 | 08-02 08:20 | P1 | 🔵 RSP | Detection confirmed | EVD-001/005 | ⏱ MTTD end (~17.5 hrs) ✉ |
| 10 | 08-02 08:35 | P1 | 🔵 RSP | SEV2 assigned | — | |
| 11 | 08-02 09:00–09:20 | P2 | 🔵 RSP | Tokens revoked, password reset, inbox rule removed, CI/CD credential revoked | action log | ⏱ MTTC ✉ |
| 12 | 08-02 09:30–14:00 | P2 | 🔵 RSP | Remote live triage + forensic imaging of Dana's laptop | EVD-003/004 | |
| 13 | 08-02 10:15 | P2 | 🔵 RSP | Tenant-wide IOC pivot — no further accounts affected | — | |
| 14 | 08-03–08-04 | P3 | 🔵 RSP | Root cause remediation; over-provisioned role removed | audit log | ✉ |
| 15 | 08-04 16:00 | P3 | 🔵 RSP | CI/CD chain rebuild complete (Section 5.2 policy) | change ticket | |
| 16 | 08-04 18:00 | P4 | 🔵 RSP | Return to production; SEV2 monitoring window begins | — | ⏱ MTTR ✉ |
| 17 | 08-10 | P4 | 🔵 RSP | Dana's laptop re-provisioned on her return from PTO | change ticket | |
| 18 | 09-03 | P5 | 🔵 RSP | 30-day monitoring window closes, no recurrence — case closed | — | ✉ |

*Row 1: not attacker activity — Dana's own legitimate sign-in, included for context.*

---

## Notification Log

| Date/Time (UTC) | Phase | Template Used | Recipient(s) | Method | Sent By | Confirmed Received |
|---|---|---|---|---|---|---|
| 2026-08-02 08:40 | Detection | Template 1 | Michael Torres (CTO), David Chen (Legal) | Email | R. Alvarez | Yes |
| 2026-08-02 09:30 | Containment | Template 2 | Michael Torres, David Chen | Email | R. Alvarez | Yes |
| 2026-08-04 09:00 | Eradication | Template 3 | Michael Torres, David Chen | Email | R. Alvarez | Yes |
| 2026-08-04 18:15 | Recovery | Template 4 | Michael Torres, David Chen, Dana Whitfield | Email | R. Alvarez | Yes |
| 2026-09-03 10:00 | Post-Incident | Template 5 | Michael Torres, David Chen, full response team | Email | R. Alvarez | Yes |

*No insurance/legal package row: SEV2 trigger table marks this
"likely required, confirm policy" — Legal reviewed and determined
this incident fell under the policy's materiality threshold and did
not require carrier notification. That determination itself is
logged in the insurance/legal package per its own process, even
though no notification was ultimately sent.*

---

## Metrics Summary

| Metric | Value |
|---|---|
| Time to Detect (MTTD) | ~17h 33m |
| Time to Contain (MTTC) | ~1h (identity/CI/CD layer) |
| Time to Recover (MTTR) | ~56h 40m from containment |
| Total Case Duration | 08-01 detection-alert-fire → 09-03 closure ≈ 33 days |
| Total notifications sent | 5 |
| Notification cadence compliance | On track — no gaps |

**Cadence gap notes:** None. MTTD reflects a deliberate detection-tooling
tradeoff (Annex 2a's periodic-review design for statistical alerts), not
a cadence failure — see the working timeline's dwell-time summary for
the full explanation.
