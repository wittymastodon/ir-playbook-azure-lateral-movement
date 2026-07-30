# Scenario — Incident Narrative

> **Purpose:** the worked example this playbook has been building toward.
> Everything below is fictional (org, people, IPs, dates) but built to be
> technically coherent against the framework in Sections 1–5. This
> narrative is the source the timeline, post-incident report, and comms
> templates get filled in from — write this first, populate those second.
>
> **Revision note:** this replaces an earlier pure-AiTM-relay draft. This
> version uses an endpoint infostealer instead, specifically so the
> worked example exercises Annex 3a (live triage) and Section 3.2
> (forensic imaging) — neither of which the original draft touched, since
> nothing was ever compromised on the victim's actual device.

---

## Organization & Cast

**Randstrafe Software Inc.** — mid-size B2B SaaS company (~650 employees),
fully remote, Azure/Entra ID-native, no on-prem AD. Matches Section 1.1.

| Role (Section 1.2) | Name | Title |
|---|---|---|
| Incident Commander | Priya Nandakumar | Security Team Lead |
| Technical Lead | Marcus Ito | Senior Security Engineer |
| Communications Lead | Renata Alvarez | Security Manager |
| Scribe | Jordan Blake | Security Analyst (also first-triage responder) |
| Legal/Privacy Liaison | David Chen | In-house Counsel |
| Executive Sponsor | Michael Torres | CTO |
| **Victim** | **Dana Whitfield** | Marketing Coordinator — standard user, no privileged Entra ID role, but holds `Storage Blob Data Reader` on the shared `stra-ops-assets` storage account from a past cross-team project — a small over-provisioning that becomes relevant later |

**Case #:** STRA-2026-0801-01

---

## Pre-Incident Context

Dana is on pre-approved PTO in Lisbon, Portugal, Aug 1–10, 2026 — logged
with her manager and visible on the shared team calendar.

---

## Incident Narrative

**Aug 1, 2026, 09:14 UTC** — Dana signs into Microsoft 365 from her hotel
in Lisbon for the first time this trip. This is a genuinely new location
for her account, and Entra ID Protection flags the sign-in with an
**atypical travel / unfamiliar sign-in properties** risk detection —
correctly, since the system has no way yet to know this is expected. This
sign-in is legitimate: correct credentials, MFA satisfied, and it really
is Dana.

**09:20 UTC** — Jordan Blake reviews the risk detection per Section 2.2,
confirms it against the team's shared PTO calendar, and logs a **false
positive determination with reasoning** per Section 2.5: *"Sign-in
consistent with approved PTO (Lisbon, Aug 1–10) — no action."* This is
the correct call at the time, made with the right process, and it's
worth being explicit about that: **nothing was ignored or missed here.**
The initial signal was genuinely low-confidence and correctly resolved.
What comes next is unrelated in origin.

**14:12 UTC** — A phishing email arrives in Dana's inbox — unrelated to
the morning's travel-alert review, and likely opportunistic rather than
targeted at her specifically. Spoofed as a shared-file notification
("Q3_Campaign_Budget.xlsm — shared with you"), the attachment is a
macro-enabled document that, when opened, silently installs a commodity
infostealer designed to harvest cached browser session data.

**14:47 UTC** — Dana opens the attachment on hotel WiFi, believing it's a
legitimate file from a colleague. Nothing appears to happen — the decoy
document opens normally — while the infostealer installs in the
background and begins harvesting locally cached browser data, including
the session token/cookie for her active Entra ID session.

**~15:00 UTC** — Dana locks her laptop screen to step out. The device
stays powered on and connected to hotel WiFi; the cached session token
remains valid and present in browser storage while she's away — the
infostealer doesn't need her actively working, just the token sitting
where it already is.

**15:19 UTC** — The attacker replays the harvested session token from
separate infrastructure — a datacenter IP on a hosting-provider ASN, not
Lisbon — opening an authenticated Graph API/OWA session. **No MFA
challenge fires**, because token replay isn't a fresh interactive
sign-in; the session is already authenticated. This is the moment your
original framing was pointing at, and it's the crux of the whole
scenario: the *theft* happened silently on Dana's own device while she
was away from her screen, and the *reuse* happens minutes later from
infrastructure that has nothing to do with her at all.

**15:24 UTC** — The attacker enumerates Dana's mailbox and OneDrive via
the hijacked session.

**15:31 UTC** — The attacker creates an inbox rule forwarding mail
containing "invoice," "wire," or "payment" to an external address.

**15:40 UTC** — The attacker pivots to Azure resources reachable under
Dana's actual permissions and accesses the `stra-ops-assets` storage
account (the over-provisioned `Storage Blob Data Reader` access flagged
above — a real contributing factor, not just narrative color), downloading
a batch of files.

**15:52 UTC** — Among the downloaded files is `pipeline-deploy-config.json`
— a leftover configuration file accidentally left in the storage account
by an engineer, containing a **CI/CD service principal's client ID and
secret**. This is a realistic, common finding: pipeline secrets do end up
sitting in blob storage by accident.

**16:00 UTC, Aug 1** — The attacker authenticates to the CI/CD platform directly
using the discovered service principal credential and begins enumerating
pipelines and repositories. This is a materially different kind of
access than anything else in this incident — a working credential with
legitimate CI/CD permissions, used successfully. **This is the moment
that triggers Section 5.2's severity-scaled CI/CD recovery policy**
(confirmed privileged CI/CD access reached + confirmed actions-on-objective
→ full rebuild across the CI/CD chain, not just credential rotation),
independent of the incident's overall Entra-based severity rating below.

**16:05 UTC, Aug 1 (Saturday)** — A statistical detection (Annex 2a,
Section 5 — first-time-device/user-agent baseline) fires against the
15:19 OWA session: the device fingerprint has never been associated with
Dana's account, despite the source geography looking superficially
plausible. **The automated query runs on schedule regardless of day —
tooling doesn't take weekends.**

**Detection confirmed only at 08:20 UTC, Aug 2 (Sunday) — a ~17.5 hour
gap, and this is deliberate, not sloppy.** Randstrafe doesn't run a 24/7
SOC (Section 1.1), and per Annex 2a's own tuning notes, statistical
baseline alerts like this one are explicitly built for **periodic
dashboard review, not real-time paging** — only the highest-confidence,
lowest-false-positive signals (legacy auth, federated identity
credentials) are configured to page immediately. This alert sat in the
review queue until the security team's once-daily weekend dashboard
check at 08:00 UTC. Jordan Blake picks it up there, cross-references
against the earlier travel-alert review and the audit log, and finds the
unauthorized inbox rule within about 20 minutes. **This dwell gap is the
direct, honest cost of the tuning tradeoff Annex 2a already documents —
worth carrying into Lessons Learned as its own finding, not just
narrative color.**

**16:22 UTC, Aug 2 (Sunday)** — Severity assigned: **SEV2**, per Section 2.6 decision
order item 3 (confirmed compromised standard-privilege account with
evidence of follow-on activity). The CI/CD compromise, discovered
slightly later during Section 3.7.1 pivoting, doesn't change this —
no Entra ID privileged directory role was ever touched, which is what
Section 2.6's SEV1 criteria actually key on. The CI/CD exposure is
handled through Section 5.2's own severity-scaled recovery logic
instead, which operates on a separate axis from the Entra severity
scale — this incident demonstrates both operating independently and
correctly at the same time.

---

## Root Cause

Two compounding factors, not one:
1. **Endpoint compromise via phishing-delivered infostealer**, which harvested a valid Entra ID session token from browser storage — MFA was correctly enforced at original authentication and was never bypassed; the token was stolen *after* successful auth, not instead of it.
2. **Credential hygiene gap**: a CI/CD service principal secret was left in a storage account reachable by a standard user account with broader-than-necessary permissions (`Storage Blob Data Reader` on `stra-ops-assets`, provisioned for a past project and never revoked) — this is what let a marketing-account compromise reach CI/CD infrastructure at all.

---

## Severity Justification

| Section 2.6 criterion | Applies? |
|---|---|
| Privileged Entra ID role involved | No |
| Unauthorized role assignment / high-risk app registration / federated identity credential | No |
| Compromised standard-privilege account with confirmed follow-on activity | **Yes — match** |
| **→ Overall incident SEV2** | Assigned |

| Section 5.2 CI/CD factor | Applies? |
|---|---|
| Privileged CI/CD access reached | **Yes** — working service principal credential used successfully |
| Confirmed actions-on-objective in CI/CD scope | **Yes** — pipeline/repo enumeration confirmed |
| **→ CI/CD chain: full rebuild, not restore** | Triggered, independent of overall SEV2 |

---

## Gaps This Scenario Revealed in the Playbook

- **Section 2.3's Initial Access category has no entry for browser
  session-token theft via infostealer.** Recommend adding:
  - `T1566.002` – Phishing: Spearphishing Link (delivery)
  - `T1204.002` – User Execution: Malicious File (Dana opening the attachment)
  - `T1539` – Steal Web Session Cookie (the actual theft mechanism)
- **Over-provisioned standard-user access is itself an unaddressed
  IOC category** — Dana's leftover `Storage Blob Data Reader` role from a
  past project isn't anomalous on its own (it's not new, it's not a
  privilege escalation event), so nothing in the current Section 2.3 list
  would have flagged it *before* the incident. This is an access-review
  gap, not a detection gap — worth a standing recommendation in Lessons
  Learned about periodic access recertification, not a new IOC.

Both are logged as per-incident recommendations in the Lessons Learned
document, not just noted here.

---

## Evidence Inventory (feeds EVD-### assignment in the timeline)

| Ref | Item |
|---|---|
| EVD-001 | Entra ID sign-in log export (09:14 UTC travel alert + 15:19 UTC token-replay session) |
| EVD-002 | Phishing email + malicious attachment (`Q3_Campaign_Budget.xlsm`) |
| EVD-003 | Dana's laptop — forensic disk image (FTK Imager, remote acquisition) |
| EVD-004 | Dana's laptop — memory capture (FTK Imager, pre-imaging) |
| EVD-005 | Exchange/Entra audit log export (inbox rule creation) |
| EVD-006 | Azure Storage Account access log (`stra-ops-assets`) |
| EVD-007 | `pipeline-deploy-config.json` (recovered, contains the exposed secret) |
| EVD-008 | CI/CD platform authentication log (service principal sign-in, pipeline/repo enumeration) |

---

## Next steps
- [ ] Populate `incident-timeline-template.md` and `incident-timeline-final.md` with these events, timestamps, and EVD-### IDs
- [ ] Add the three ATT&CK IDs above to Section 2.3 as a real playbook update
- [ ] Add both Gaps items to Lessons Learned as per-incident recommendations
- [ ] Fill the post-incident report, comms templates (all 5 phases), and insurance package (SEV2 → "likely required, check policy" per that document's trigger table)
