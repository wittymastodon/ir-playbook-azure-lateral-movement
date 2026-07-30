# Templates

Reusable, blank artifacts — copy per incident, don't edit these files
directly. Each is referenced from the playbook (see `../playbook/`) at
the point in the incident lifecycle where it gets created.

For a fully filled-in example of every template below, see
`../scenario/` (Case STRA-2026-0801-01).

---

## How these documents depend on each other

```mermaid
flowchart LR
    WS["Investigation Worksheet PDF
started: Detection"] -->|"Evidence IDs, Exec Summary, Root Cause"| TLW["Incident Timeline, Working
Detection through Closure"]
    WS -->|"Exec Summary, Root Cause"| CT["Comms Templates x5
one per phase"]
    TLW -->|"finalized at Closure"| TLF["Incident Timeline, Final
Post-Incident"]
    TLF -->|"MTTD / MTTC / MTTR
never recalculated"| PIR["Post-Incident Report
Post-Incident"]
    WS -->|"evidence table rollup"| PIR
    IOC["Section 3.7.1 IOC Pivot"] -->|"union of IOCs"| PIR
    PIR -->|"Root Cause
must match verbatim"| CT5["Closure Email
Comms Template 5"]
    PIR -->|"Root Cause + scope"| ILP["Insurance and Legal Package
conditional, SEV1/2"]
    PIR -->|"Root Cause"| LL["Lessons Learned
SMART Goals, Post-Incident"]
    LL -.->|"approved standing fixes"| PB["Playbook Sections 1-5
edited directly"]
```

**Read this before filling anything in:** solid arrows are automatic
data pulls — e.g., the Post-Incident Report's Metrics section is pulled
from the finalized timeline's dwell-time summary and should never be
recalculated independently. The one dashed arrow (Lessons Learned →
Playbook Sections) is the exception — that's a human decision made at
the Section 6.4 lessons-learned meeting, not an automatic step.

The practical implication: **fill these out roughly in the order the
diagram flows**, left to right. Trying to write the Post-Incident Report
before the timeline is finalized means guessing at metrics you'll have
to go back and correct.

---

## Templates in this folder

| File | Created during | Depends on |
|---|---|---|
| `ir_billable_sheet.pdf` | Detection onward | — (source of truth for Evidence IDs, Exec Summary, Root Cause) |
| `incident-timeline-template.md` | Detection through Closure | Worksheet |
| `incident-timeline-final.md` | Post-Incident | Working timeline |
| `comms-templates.md` | One email per phase | Worksheet (Exec Summary, Root Cause) |
| `post-incident-report.md` | Post-Incident | Worksheet, finalized timeline, Section 3.7.1 IOC pivot |
| `cyber-insurance-legal-notification.md` | Conditional — drafted early if SEV1/SEV2, finalized once Root Cause is confirmed | Post-Incident Report's Root Cause |
| `lessons-learned-smart-goals.md` | Post-Incident | Post-Incident Report's Root Cause |

---

## Shared conventions across every template

- **Evidence IDs** (`EVD-001`, `EVD-002`, ...) — assigned once at
  collection (playbook Section 3.2.3), referenced identically in every
  document that touches that evidence item. Never re-describe the same
  item differently across documents.
- **Document Revision fields** — every template that gets signed off
  (worksheet, post-incident report, insurance package, lessons learned,
  finalized timeline) carries a Document Revision + Last Updated field.
  A material change after sign-off gets a new revision entry, not a
  silent edit.
- **Root Cause consistency** — the Post-Incident Report's Root Cause
  section is the single source of truth. The Closure email and the
  Insurance/Legal package both have to match it verbatim — see the
  diagram above for exactly which documents that constraint touches.
