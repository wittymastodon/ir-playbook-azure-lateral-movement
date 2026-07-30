# Incident Response Playbook — Unauthorized Access & Lateral Movement in Azure/Entra ID

![Status](https://img.shields.io/badge/status-complete-brightgreen)
![License](https://img.shields.io/badge/license-CC%20BY%204.0-blue)

> **This is a portfolio project.** The organization ("Randstrafe Software
> Inc."), all personnel, IP addresses, case numbers, and incident details
> are entirely fictional, built to be technically coherent — not drawn
> from or representative of any real client engagement.

---

## Table of Contents
- [Overview](#overview)
- [Why This Project](#why-this-project)
- [Development Timeline](#development-timeline)
- [Repository Structure](#repository-structure)
- [What's Inside](#whats-inside)
- [Diagrams](#diagrams)
- [Key Design Decisions](#key-design-decisions)
- [Tools & Technologies Referenced](#tools--technologies-referenced)
- [How to Use This Repository](#how-to-use-this-repository)
- [Coming Soon](#coming-soon)
- [License](#license)

---

## Overview

A complete incident response playbook for a cloud-native Azure/Entra ID
environment (no on-premises Active Directory), covering the full NIST
SP 800-61-based lifecycle — Preparation, Detection & Analysis,
Containment, Eradication, Recovery, and Post-Incident Activity — built
around a specific, technically detailed scenario: unauthorized access
and lateral movement originating from a compromised identity.

The repo has three parts, and they're meant to be read in relationship
to each other, not as three separate things:

- **`playbook/`** — the reusable framework. Read this to understand the process.
- **`templates/`** — blank, copy-per-incident artifacts the playbook process produces. Read this to see what you'd actually fill out.
- **`scenario/`** — a fully worked example (Case STRA-2026-0801-01), showing every template filled in against one coherent, realistic incident, plus a tabletop exercise built from it.

---

## Why This Project

Two goals drove this, and they pulled in slightly different directions
on purpose:

1. **Demonstrate practical IR framework knowledge** for a modern,
   cloud-first environment — Entra ID lateral movement was chosen over a
   more common ransomware scenario specifically because it's less
   templated territory and forces engagement with identity-centric
   attack patterns (token theft, service principal abuse, Conditional
   Access) rather than classic endpoint/domain-controller techniques.
2. **Build something operationally real**, not just illustrative — the
   investigation worksheet started from a form already in use for actual
   billable client work, and the playbook's containment/eradication
   logic was written to hold up under actual scrutiny (evidence
   chain-of-custody, legal escalation triggers, severity-tiered
   monitoring windows), not just to look complete.

---

## Development Timeline

Presented by phase rather than calendar date — the actual pace varied,
and a phase-based description is a more honest and more useful summary
of the work than a day count would be.

| Phase | What happened | Why |
|---|---|---|
| **Scenario framing** | Chose Entra ID-native lateral movement over ransomware; scoped the environment (fully remote, no on-prem AD, mid-size org) | Sets every downstream technical decision — tooling, containment actions, and severity logic all had to match a cloud-only identity model |
| **Framework build (Sections 1–5)** | Preparation through Recovery drafted section by section, each cross-referencing the last | Each section's severity/containment/recovery logic depends on the ones before it — building linearly kept the cross-references honest |
| **Detection engineering** | Splunk SPL queries built and mapped to IOC categories and MITRE ATT&CK technique IDs; statistical baselining and email/SMTP monitoring added | A playbook that says "check the SIEM" without showing actual queries doesn't demonstrate real fluency |
| **Forensics & containment depth** | Live-triage toolkit (TCPView, Process Explorer, Autoruns, Procmon) and OS-specific forensic imaging procedures added, with an explicit chain-of-custody/Evidence ID convention | Containment without evidence preservation discipline isn't defensible if a case ever needs to hold up under scrutiny |
| **Recovery policy** | CI/CD restore-vs-rebuild policy defined, severity-scaled by compromised-account access level and confirmed impact | Modern incidents routinely touch build/deploy infrastructure — a playbook that stops at "restore from backup" misses real risk |
| **Quality review pass** | A structured self-review surfaced real gaps: no worked example, no ATT&CK mapping, no diagrams, missing Post-Incident section, no tabletop | Building without checking your own work invites exactly the blind spots this pass caught |
| **Worked example** | A full fictional incident (Case STRA-2026-0801-01) built and carried through every template — narrative, timeline, post-incident report, stakeholder comms, insurance/legal review, lessons learned | Templates alone don't prove the framework works; a filled example does |
| **Tabletop & Section 6** | Narrative-driven (not slide-based) tabletop exercise built from the worked example; the previously-missing Post-Incident Activity section written | Closes the loop from "here's a framework" to "here's how a team would actually practice it" |
| **Diagrams & repository structure** | Attack-path, templates-relationship, and response-flow diagrams built in Mermaid (renders natively on GitHub); repo reorganized into `playbook/` / `scenario/` / `templates/` | Structure and visuals are what make a technical repo actually navigable, not just complete |

---

## Repository Structure

```
ir-playbook-azure-lateral-movement/
├── README.md
├── playbook/
│   ├── 01-preparation.md
│   ├── 02-detection-analysis.md
│   ├── 02a-detection-queries-splunk.md
│   ├── 03-containment.md
│   ├── 03a-live-triage-network-annex.md
│   ├── 04-eradication.md
│   ├── 05-recovery.md
│   ├── 06-post-incident-activity.md
│   └── diagram-response-flow.md
├── scenario/
│   ├── scenario-narrative.md
│   ├── scenario-timeline-STRA-2026-0801-01.md
│   ├── scenario-timeline-final-STRA-2026-0801-01.md
│   ├── case-report-STRA-2026-0801-01.md
│   ├── case-comms-STRA-2026-0801-01.md
│   ├── case-insurance-legal-STRA-2026-0801-01.md
│   ├── case-lessons-learned-STRA-2026-0801-01.md
│   ├── diagram-attack-path-STRA-2026-0801-01.md
│   ├── detection-alerts-savedsearches.conf.md
│   └── tabletop-exercise.md
└── templates/
    ├── README.md
    ├── ir_billable_sheet.pdf
    ├── incident-timeline-template.md
    ├── incident-timeline-final.md
    ├── comms-templates.md
    ├── post-incident-report.md
    ├── cyber-insurance-legal-notification.md
    └── lessons-learned-smart-goals.md
```

---

## What's Inside

**`playbook/`** — the framework itself, one file per incident-response
phase. Each section builds on the one before it: Preparation defines
roles and severity criteria that Detection & Analysis assigns against,
which Containment's decision tree keys off of, and so on through
Recovery and Post-Incident Activity.

**`templates/`** — every reusable artifact the playbook process
produces: an investigation/billing worksheet, an incident timeline, a
five-phase stakeholder comms kit, a post-incident report, a conditional
cyber-insurance/legal notification package, and a lessons-learned
document built around SMART goals. See `templates/README.md` for how
these depend on each other — worth reading before filling any of them
out, since several have hard consistency rules (e.g., root cause has to
match verbatim across three separate documents).

**`scenario/`** — Case STRA-2026-0801-01: a phishing-delivered
infostealer steals a traveling employee's session token, which gets
replayed to access a shared storage account containing an exposed
CI/CD credential. Every template in `templates/` is filled out against
this incident, plus a tabletop exercise built from the same scenario for
team practice, and a deployable Splunk detection config
(`detection-alerts-savedsearches.conf.md`) that implements one of the
case's own lessons-learned recommendations as actual alert-as-code.

---

## Diagrams

- **Attack path** (`scenario/diagram-attack-path-STRA-2026-0801-01.md`) —
  the technical chain of Case STRA-2026-0801-01, from initial phishing
  delivery through detection and containment, including the specific
  moment MFA doesn't fire and why.
- **Templates relationship** (`templates/README.md`) — how the seven
  reusable artifacts depend on each other and what data has to stay
  consistent across them.
- **Response flow** (`playbook/diagram-response-flow.md`) — high-level
  flow through all six playbook phases, including the three real
  decision points (severity assignment, contain-now-vs-observe, CI/CD
  rebuild-vs-restore) and where each stakeholder notification and
  metric boundary (MTTD/MTTC/MTTR) falls in the sequence.

All diagrams are written in Mermaid syntax, which GitHub renders
natively in-browser — no export or plugin required.

---

## Key Design Decisions

A few choices worth calling out, since they're where most of the actual
thinking happened:

- **Severity-tiered monitoring windows** (SEV1: 1 quarter, SEV2: 1
  month, SEV3: 1 week) that **taper in intensity** rather than holding
  flat — daily review early, tapering to periodic checkpoints — so
  post-incident monitoring cost stays proportionate without sacrificing
  coverage of delayed reactivation.
- **CI/CD recovery treated as its own severity axis**, independent of
  the incident's overall Entra ID severity rating — a standard-user
  account compromise can still force a full CI/CD chain rebuild if it
  reaches a working service-principal credential, regardless of whether
  any privileged directory role was ever touched.
- **A proposed policy (weekend auto-disable on pattern recurrence) was
  deliberately left unresolved** in Lessons Learned rather than adopted
  outright, because it conflicts with existing containment guidance
  (don't disable an account without evidence of active use) and
  represents a real business-disruption tradeoff that needs executive
  sign-off, not a technical default.
- **The playbook edits itself.** Two real gaps found during development
  — a missing Legal-escalation trigger for privileged-identity
  compromise, and a missing IOC category for session-token theft — were
  fixed directly in the relevant sections rather than just noted
  separately, and that process is now documented as the intended pattern
  in Section 6.6.

---

## Tools & Technologies Referenced

Microsoft Entra ID · Azure (Key Vault, Storage, NSGs/Firewall) ·
Microsoft Sentinel · Microsoft Defender for Cloud · Splunk (SPL) ·
EnCase · FTK Imager · Sysinternals (TCPView, Process Explorer, Autoruns,
Process Monitor) · Wireshark · tcpdump · MITRE ATT&CK · CI/CD platforms
generically (Azure DevOps / GitHub Actions / Jenkins-agnostic) · Mermaid

---

## How to Use This Repository

- **As a portfolio reference:** start with `scenario/scenario-narrative.md`
  for the story, then `playbook/` for the framework it's built against.
- **As a starting point for your own environment:** the `playbook/`
  sections and `templates/` are written to be adapted — swap the
  environment assumptions (Section 1.1) and tooling references for your
  own stack, but keep the structural logic (severity criteria feeding
  containment decisions feeding recovery gates) intact, since that's the
  part doing the real work.
- **As a tabletop exercise:** `scenario/tabletop-exercise.md` is
  designed to be run as-is once, then replaced with a fresh scenario for
  repeat runs with the same team.

---

## Coming Soon

This repo is functionally complete, but a few items are still actively
being finished rather than pretending they're done:

| Item | Status | Target |
|---|---|---|
| Splunk SPL query validation against a live instance | Queries in `playbook/02a-detection-queries-splunk.md` and the deployable alerts in `scenario/detection-alerts-savedsearches.conf.md` are built and internally consistent, but field names haven't yet been verified against a real Splunk Add-on for Microsoft Cloud Services deployment | Scheduled — next weekend |
| Document Revision tracking on `playbook/` Sections 1–5 | Every case-file artifact has this; the playbook sections themselves don't yet | Planned |
| Cross-incident metrics log (MTTD/MTTC/MTTR trend tracking across future cases) | Doesn't exist yet — flagged in Section 6.3 | Planned |
| Case-closure checklist added to the investigation worksheet PDF | Checklist exists in Section 6.7 text; not yet added as a PDF form field | Planned |

Why call this out explicitly rather than just quietly finishing it
before publishing: a repo that's honest about what's still in motion is
more credible than one that implies everything is permanently settled —
especially for a project meant to demonstrate real IR process maturity,
where "here's what we found still needs work" is itself part of the
point (see Section 6.5 on recommendation tracking to closure).

---

## License

Content in this repository is licensed under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — free to
reuse, adapt, and build on for your own organization's IR program, with
attribution. (Chosen over a code license like MIT because this repo is
primarily documentation and templates, not software — CC BY is the more
standard fit for that kind of content.)
