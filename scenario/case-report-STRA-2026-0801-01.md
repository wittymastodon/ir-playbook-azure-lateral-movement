# Post-Incident Report — Case STRA-2026-0801-01 (Filled Example)

> Filled from `post-incident-report.md`. Blank reusable template
> unchanged at that path.

---

## Report Header
| Field | Value |
|---|---|
| Case / Ticket # | STRA-2026-0801-01 |
| Incident Severity (final) | SEV2 |
| Incident Duration | 2026-08-02 08:20 UTC (detection) → 2026-09-03 (closure, monitoring window complete) |
| Report Prepared By | Priya Nandakumar |
| Report Date | 2026-09-03 |
| Document Revision | Rev 1.0 |
| Last Updated | 2026-09-03 by P. Nandakumar |
| Distribution | Internal (Executive Sponsor, Legal, response team) |

---

## User / Identity Information

> **Note on identifiers:** this environment is Entra ID-native with no
> on-prem Active Directory (Section 1.1), so the affected user's cloud
> identity does not have a traditional Windows SID — Entra ID identifies
> her by Object ID (a GUID). Her actual laptop, however, runs a local
> Windows OS account, which *does* have a genuine local SID — captured as
> part of the endpoint forensic image (EVD-003/EVD-004) and included here
> for completeness since it's real, useful evidence, not because the
> cloud identity has one.

| Field | Value |
|---|---|
| Affected user | Dana Whitfield |
| Role | Marketing Coordinator |
| Entra ID Object ID (cloud identity) | `a3f9c1e2-7b44-4d8a-9c11-2f6e8d4b7a90` *(fictional)* |
| User Principal Name | dana.whitfield@randstrafe.com |
| Local Windows account SID (device-level, from forensic image) | `S-1-5-21-3928374651-2847193056-1928475639-1147` *(fictional)* |
| Privileged Entra ID role | None — standard user |
| PTO / Travel Authorization Reference | HR-PTO-2026-04471 — approved 2026-07-18, Lisbon, Portugal, Aug 1–10, 2026. Cross-referenced during the Section 2.5 false-positive review at 09:20 UTC on the incident date, and again during full triage. |

---

## 1. Executive Summary

On August 1, 2026, a Randstrafe marketing employee traveling on approved
PTO opened a phishing attachment that installed a session-token-stealing
infostealer on her laptop. The attacker replayed the stolen token roughly
30 minutes later from separate infrastructure, bypassing MFA entirely
because token replay doesn't require a fresh interactive sign-in. Over
the following hour, the attacker created a mailbox forwarding rule,
accessed a shared storage account the employee had broader-than-necessary
access to, and discovered and used an exposed CI/CD service principal
credential found in that storage. An automated behavioral alert flagged
the anomalous session the same day, but confirmation waited for the
security team's next scheduled weekend review, given no 24/7 SOC
coverage — a documented tradeoff, not an oversight. The incident was
contained within roughly one hour of confirmation, fully remediated, and
closed after a 30-day monitoring period with no recurrence.

---

## 2. Root Cause

Two compounding factors:
1. **Endpoint compromise via phishing-delivered infostealer**, harvesting a valid Entra ID session token from browser storage. MFA was correctly enforced at original authentication and never bypassed — the token was stolen after successful auth, not instead of it.
2. **Credential hygiene gap**: a CI/CD service principal secret was left in a storage account reachable by a standard account with broader-than-necessary permissions (`Storage Blob Data Reader` on `stra-ops-assets`, provisioned for a past project and never revoked) — this is what let a marketing-account compromise reach CI/CD infrastructure at all.

---

## 3. Full List of Indicators of Compromise (IOCs)

| # | IOC Type | Value | First Observed | ATT&CK ID | Source / Evidence Ref |
|---|---|---|---|---|---|
| 1 | Phishing attachment | `Q3_Campaign_Budget.xlsm` (macro-enabled) | 2026-08-01 14:12 UTC | T1566.002 | EVD-002 |
| 2 | Malicious process (infostealer) | Commodity browser-session harvester (endpoint) | 2026-08-01 14:47 UTC | T1204.002 | EVD-003 |
| 3 | Session token theft | Browser-cached Entra ID session token | ~2026-08-01 15:00 UTC | T1539 | EVD-003, EVD-004 |
| 4 | Token replay source | Datacenter/hosting-provider ASN (non-Lisbon) | 2026-08-01 15:19 UTC | T1550.001 | EVD-001 |
| 5 | Malicious inbox rule | External forwarding rule (invoice/wire/payment keywords) | 2026-08-01 15:31 UTC | T1114.003 | EVD-005 |
| 6 | Exposed credential | `pipeline-deploy-config.json` (CI/CD service principal secret) | 2026-08-01 15:52 UTC | T1552.001 | EVD-007 |
| 7 | Unauthorized CI/CD authentication | Service principal sign-in to CI/CD platform | 2026-08-01 16:00 UTC | T1078.004 | EVD-008 |
| 8 | First-time device fingerprint | Unrecognized device/UA on OWA session | 2026-08-01 16:05 UTC (alert) | — | EVD-001 |

---

## 4. Affected Systems

| System / Resource | Type | Role / Criticality | Confirmed or Suspected | Remediation Status |
|---|---|---|---|---|
| Dana Whitfield — M365/Entra ID account | Identity | Standard user | Confirmed | Remediated — tokens revoked, password reset |
| Dana Whitfield — laptop | Endpoint | Standard corporate device | Confirmed | Imaged; re-provisioning deferred to 08-10 (her return from PTO), interim monitoring applied |
| `stra-ops-assets` storage account | Azure resource | Shared ops storage | Confirmed | Over-provisioned access removed |
| CI/CD service principal | Identity/service | Pipeline deployment credential | Confirmed | Revoked; full chain rebuilt per Section 5.2 |
| CI/CD pipelines, runners, artifacts | CI/CD infrastructure | Build/deploy chain | Confirmed (accessed, not confirmed tampered) | Rebuilt fresh per Section 5.2 policy |

---

## 5. Actions on Objectives

| Objective Category | Confirmed Activity | Evidence Ref | ATT&CK Tactic |
|---|---|---|---|
| Persistence established | Malicious inbox forwarding rule | EVD-005 | Persistence / Collection |
| Privilege escalation achieved | None confirmed | — | — |
| Data accessed/collected | Mailbox, OneDrive, and storage account contents enumerated/downloaded | EVD-005, EVD-006 | Collection |
| Data exfiltrated | None confirmed beyond internal access — no evidence of data leaving the tenant | — | — |
| Other impact | Unauthorized CI/CD platform access using discovered credential; pipeline/repo enumeration confirmed | EVD-008 | Lateral Movement |

---

## 6. Forensic Evidence Location

| Evidence ID | Evidence Item | Type | Storage Location | Hash | Retention / Legal Hold Status |
|---|---|---|---|---|---|
| EVD-001 | Entra ID sign-in log export | Log export | Case evidence store | N/A (log export) | Standard retention |
| EVD-002 | Phishing email + attachment | Email/file | Case evidence store | `[hash]` | Standard retention |
| EVD-003 | Laptop disk image | Disk image (E01) | Case evidence store | `[hash]` | Standard retention |
| EVD-004 | Laptop memory capture | Memory image | Case evidence store | `[hash]` | Standard retention |
| EVD-005 | Exchange/Entra audit log export | Log export | Case evidence store | N/A | Standard retention |
| EVD-006 | Storage account access log | Log export | Case evidence store | N/A | Standard retention |
| EVD-007 | `pipeline-deploy-config.json` | Recovered file | Case evidence store | `[hash]` | Standard retention |
| EVD-008 | CI/CD platform auth log | Log export | Case evidence store | N/A | Standard retention |

*No legal hold applied — Legal reviewed and determined this incident did
not meet the threshold requiring hold or carrier notification (see
insurance/legal package for that determination).*

---

## 7. Metrics

| Metric | Value | Calculation basis |
|---|---|---|
| Time to Detect (MTTD) | ~17h 33m | 2026-08-01 14:47 (compromise) → 2026-08-02 08:20 (confirmed) |
| Time to Contain (MTTC) | ~1h | Detection confirmation → identity/CI/CD containment complete (09:20 UTC) |
| Time to Recover (MTTR) | ~56h 40m | Containment complete → return to production (2026-08-04 18:00) |
| Total Case Duration | ~33 days | Detection → closure (including 30-day monitoring window) |

---

## 8. Sign-Off

| Role | Name | Signature | Date |
|---|---|---|---|
| Incident Commander | Priya Nandakumar | *(signed)* | 2026-09-03 |
| Technical Lead | Marcus Ito | *(signed)* | 2026-09-03 |
| Legal/Privacy Liaison | David Chen | *(signed)* | 2026-09-03 |
| Executive Sponsor | Michael Torres | *(signed)* | 2026-09-03 |
