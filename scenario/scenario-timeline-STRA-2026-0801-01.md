# Incident Response Playbook — Incident Timeline (Working — Case STRA-2026-0801-01)

> Populated from `scenario-narrative.md`. This is the live/working
> version — logged in real time during an actual incident; here it's
> filled retroactively from the worked example for portfolio purposes.
> See `incident-timeline-final.md` for the presentation-ready version
> with legend and notification log.

**Case #:** STRA-2026-0801-01 | **Severity:** SEV2 | **Org:** Randstrafe Software Inc.

---

## Timeline Table

| # | Timestamp (UTC) | Phase | Actor | Event / Action | ATT&CK ID | Evidence ID | Logged By | Notes |
|---|---|---|---|---|---|---|---|---|
| 1 | 2026-08-01 09:14 | Detection | Attacker* | Dana signs into M365 from Lisbon hotel — genuinely legitimate sign-in, first time from this location | T1078.004 | EVD-001 | J. Blake | *Not attacker activity — Dana's own legitimate action. Flagged by Entra ID Protection as atypical travel. |
| 2 | 2026-08-01 09:20 | Detection | Responder | Risk detection reviewed against team PTO calendar; false-positive determination logged with reasoning per Section 2.5 | — | EVD-001 | J. Blake | Correct call at the time — nothing missed here |
| 3 | 2026-08-01 14:12 | Initial Access | Attacker | Phishing email delivered — spoofed shared-file notification with malicious macro attachment | T1566.002 | EVD-002 | J. Blake | Opportunistic, not targeted |
| 4 | 2026-08-01 14:47 | Initial Access | Attacker | Dana opens attachment; infostealer silently installs, begins harvesting browser session data | T1204.002 | EVD-002, EVD-003 | J. Blake | ⏱ MTTD start — earliest confirmed attacker-caused compromise |
| 5 | 2026-08-01 ~15:00 | Initial Access | Attacker | Session token harvested from browser storage while Dana's screen is locked, device still online | T1539 | EVD-003, EVD-004 | J. Blake | |
| 6 | 2026-08-01 15:19 | Privilege Escalation / Lateral Movement | Attacker | Harvested session token replayed from separate attacker infrastructure — no MFA challenge (token replay, not fresh sign-in) | T1550.001 | EVD-001 | J. Blake | Different ASN/geo than Dana's actual location |
| 7 | 2026-08-01 15:24 | Lateral Movement | Attacker | Mailbox and OneDrive enumerated via hijacked session | T1526 | EVD-005 | J. Blake | |
| 8 | 2026-08-01 15:31 | Lateral Movement / Persistence | Attacker | Inbox forwarding rule created (keywords: invoice, wire, payment → external address) | T1114.003 | EVD-005 | J. Blake | |
| 9 | 2026-08-01 15:40 | Lateral Movement | Attacker | Storage account `stra-ops-assets` accessed via Dana's over-provisioned role; files downloaded | T1530 | EVD-006 | J. Blake | Root-cause contributing factor: stale permission from past project |
| 10 | 2026-08-01 15:52 | Lateral Movement | Attacker | Exposed CI/CD service principal credential discovered in downloaded `pipeline-deploy-config.json` | T1552.001 | EVD-007 | J. Blake | |
| 11 | 2026-08-01 16:00 | Lateral Movement | Attacker | CI/CD platform authenticated to directly using discovered credential; pipelines/repos enumerated | T1078.004 | EVD-008 | J. Blake | Triggers Section 5.2 CI/CD severity-scaled rebuild policy |
| 12 | 2026-08-01 16:05 | Detection | System | Statistical detection (Annex 2a §5, first-time device/UA baseline) fires against the 15:19 session | — | EVD-001 | (automated) | Alert enters weekend dashboard review queue, not paged real-time — per Annex 2a's own tuning guidance |
| 13 | 2026-08-02 08:00 | Detection | Responder | Once-daily weekend dashboard review begins | — | — | J. Blake | |
| 14 | 2026-08-02 08:20 | Detection | Responder | Detection confirmed — device mismatch + unauthorized inbox rule cross-referenced | — | EVD-001, EVD-005 | J. Blake | ⏱ MTTD end (~17.5 hrs from event #4) |
| 15 | 2026-08-02 08:35 | Detection | Responder | Severity assigned: SEV2 per Section 2.6 item 3 | — | worksheet case # | J. Blake | |
| 16 | 2026-08-02 09:00 | Containment | Responder | Session/refresh tokens revoked for Dana's account | — | action log | M. Ito | Path A, Section 3.3 |
| 17 | 2026-08-02 09:05 | Containment | Responder | Password reset forced (out-of-band) | — | action log | M. Ito | |
| 18 | 2026-08-02 09:10 | Containment | Responder | Malicious inbox rule removed | — | action log | M. Ito | |
| 19 | 2026-08-02 09:15 | Containment | Responder | CI/CD service principal credential revoked | — | action log | M. Ito | Path C, Section 3.3 |
| 20 | 2026-08-02 09:20 | Containment | Responder | Containment complete (identity + CI/CD layer) | — | worksheet case # | M. Ito | ⏱ MTTC — endpoint imaging continues in parallel below |
| 21 | 2026-08-02 09:30–14:00 | Containment | Responder | Remote live triage (Annex 3a toolkit) + memory capture + disk image of Dana's laptop | — | EVD-003, EVD-004 | M. Ito | Remote acquisition — fully remote workforce process |
| 22 | 2026-08-02 10:15 | Containment | Responder | Section 3.7.1 IOC pivot run tenant-wide — no additional affected accounts found | — | worksheet case # | M. Ito | |
| 23 | 2026-08-03 – 08-04 | Eradication | Responder | Root cause remediation: `Storage Blob Data Reader` role removed from Dana's account; access recertification flagged (see Lessons Learned) | — | audit log | M. Ito | |
| 24 | 2026-08-04 16:00 | Eradication | Responder | CI/CD chain rebuild complete per Section 5.2 (repo system rebuilt fresh; pipelines/runners restored from pre-compromise snapshot + Section 4.3 baseline validation) | — | change ticket | M. Ito | |
| 25 | 2026-08-04 18:00 | Recovery | Responder | Systems returned to production; SEV2 monitoring window (30 days, tapering) begins | — | worksheet case # | P. Nandakumar | ⏱ MTTR |
| 26 | 2026-08-10 | Recovery | Responder | Dana returns from PTO; laptop re-provisioned from known-good image per Section 4.2 (deferred during her travel — interim compensating controls applied in the meantime) | — | change ticket | M. Ito | |

*(Row 1 is included for completeness/context but is not attacker
activity — see Notes. MTTD is calculated from Row 4, the actual point of
compromise.)*

---

## Dwell Time Summary

- Earliest confirmed attacker-caused compromise: **2026-08-01 14:47 UTC** (infostealer execution)
- Detection confirmed: **2026-08-02 08:20 UTC** → **MTTD ≈ 17 hours 33 minutes**
- Containment complete (identity/CI/CD layer): **2026-08-02 09:20 UTC** → **MTTC ≈ 1 hour from detection**
- Recovery / return to production: **2026-08-04 18:00 UTC** → **MTTR ≈ 56 hours 40 minutes from containment**

**Why MTTD is ~17.5 hours, not minutes:** this is not a detection failure
— the automated statistical alert fired within minutes of the anomalous
session (16:05 UTC, same day). The gap is entirely the time between alert
and human confirmation, which is exactly what Annex 2a's own tuning
guidance predicts: statistical/baseline alerts are deliberately built for
periodic review rather than real-time paging (to avoid false-positive
fatigue), and this incident happened to land in a weekend review window
for a company without 24/7 SOC coverage (Section 1.1). This tradeoff is
carried into Lessons Learned as its own finding rather than treated as a
process failure.

## Known Gaps in the Timeline
None — this is a constructed worked example, not a real investigation
with genuine evidentiary gaps. A real case would document any period
where evidence didn't clearly establish what happened.

## Cross-References
- Investigation worksheet case number: STRA-2026-0801-01
- Section 3.7.1 IOC pivot findings: no additional affected accounts (Row 22)
- Post-incident report reference: `post-incident-report.md` (Case STRA-2026-0801-01)
