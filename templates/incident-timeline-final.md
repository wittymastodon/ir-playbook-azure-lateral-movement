# Incident Response Playbook — Finalized Incident Timeline (with Key & Notification Log)

> **Template — plug and play.** This is the *presentation-ready* version
> of the working incident timeline (see `incident-timeline-template.md`)
> — same underlying data, cleaned up and annotated for inclusion in the
> post-incident report or an external-facing summary. The working
> timeline stays the source of truth during the incident; this version is
> produced once the incident is substantially closed out.

| Case / Ticket # | Document Revision | Last Updated |
|---|---|---|
| `[ ]` | `[e.g. Rev 1.0]` | `[date]` by `[name]` |

---

## Key / Legend

| Symbol / Abbreviation | Meaning |
|---|---|
| 🔴 **ATK** | Attacker action (inferred from evidence) |
| 🔵 **RSP** | Responder action |
| ⚪ **SYS** | Automated system/tooling action (e.g. an alert firing, a scheduled scan) |
| **P1–P5** | Phase: P1 = Detection & Analysis, P2 = Containment, P3 = Eradication, P4 = Recovery, P5 = Post-Incident |
| ✉ | A stakeholder notification was sent at this point — cross-reference the Notification Log below |
| ⏱ | Marks a metric boundary (detection, containment complete, recovery complete) — feeds the Section 6 / post-incident report metrics table |

All timestamps in **UTC**. Where source logs were in local time, the
original is noted in parentheses. **Evidence ID** column uses the
case-scoped `EVD-###` convention established in Section 3.2.3 — the same
ID referenced in the post-incident report and any insurance/legal
package.

---

## Timeline

| # | Timestamp (UTC) | Phase | Actor | Event | Evidence ID (EVD-###) | Flags |
|---|---|---|---|---|---|---|
| 1 | | P1 | 🔴 ATK | | | |
| 2 | | P1 | ⚪ SYS | *(detection alert fired)* | | ⏱ MTTD start-to-here |
| 3 | | P1 | 🔵 RSP | *(triage/confirmation, severity assigned)* | | ✉ |
| 4 | | P2 | 🔵 RSP | | | |
| 5 | | P2 | 🔵 RSP | *(containment complete)* | | ⏱ MTTC |
| 6 | | P3 | 🔵 RSP | | | |
| 7 | | P4 | 🔵 RSP | *(return to production)* | | ⏱ MTTR ✉ |
| 8 | | P5 | 🔵 RSP | *(monitoring window closed, case closed)* | | ✉ |
| … | | | | | | |

*(Structural example rows only — replace with actual incident data,
pulled directly from the working timeline template rather than
re-transcribed from memory.)*

---

## Notification Log

*Tracks every stakeholder communication sent during the incident —
cross-references the Comms Templates document and the ✉ flags above.
This is the audit trail answering "who knew what, and when."*

| Date/Time (UTC) | Phase | Template Used | Recipient(s) | Method | Sent By | Confirmed Received/Acknowledged |
|---|---|---|---|---|---|---|
| | Detection | Template 1 | | | | |
| | Containment | Template 2 | | | | |
| | Eradication | Template 3 | | | | |
| | Recovery | Template 4 | | | | |
| | Post-Incident | Template 5 | | | | |
| | *(Insurance/Legal, if triggered)* | Cyber Insurance Notification Package | | | | |

*If a phase had multiple updates (e.g. several 30-minute SEV1 cadence
updates during Containment), log each one as its own row rather than
collapsing them — this table is the record that the Section 1.5 cadence
commitment was actually honored, not just planned.*

---

## Metrics Summary (pulled from ⏱ markers above)

| Metric | Value |
|---|---|
| Time to Detect (MTTD) | `[ ]` |
| Time to Contain (MTTC) | `[ ]` |
| Time to Recover (MTTR) | `[ ]` |
| Total notifications sent | `[ ]` |
| Notification cadence compliance (per Section 1.5) | `[On track / Gaps noted below]` |

**Cadence gap notes (if any):** `[document any point where the Section
1.5 update cadence lapsed — this belongs in lessons learned, not silently
omitted]`
