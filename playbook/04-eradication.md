# Incident Response Playbook — Section 4: Eradication

> **Scenario:** Unauthorized access / lateral movement, Entra ID-native
> Azure environment, fully remote workforce. Eradication here happens on
> the **live environment** (or its replacement — see 4.2), informed by
> analysis performed on the forensic copies per Section 3.2.4. Analysis
> stays on copies; remediation acts on the real thing. This section
> assumes Section 3.7's scope validation is complete and hasn't turned up
> unresolved findings — if it has, those get contained (Section 3) before
> proceeding here, not folded into eradication mid-stream.

---

## 4.1 Root Cause Identification

Trace the confirmed incident back to its initial access vector using what
Sections 2–3 have already produced — this is synthesis, not new
investigation:

- Which Section 2.3 IOC category matched the initial access point (phished credential, leaked credential, legacy-auth bypass, etc.)?
- What did Section 3.7.1's IOC pivot confirm about the actual scope — single account, or broader than first assessed?
- What did the Annex 3a live-triage and network capture confirm about how the attacker moved once inside?

Document the finding in the investigation worksheet's Root Cause field.
Root cause should be specific enough to drive the removal and patching
actions below — "phishing" is a start; "credential harvested via a
phishing page that bypassed MFA through a legacy-auth-capable mail
client" is a root cause that tells you exactly what to fix.

---

## 4.2 Removal Actions

**Principle:** where a containment action in Section 3.3 was reversible
by design (e.g. disabled account, revoked token), eradication is where it
becomes permanent or gets formally closed out. Where containment was a
stopgap (e.g. a temporary Conditional Access block), eradication is where
you decide whether it becomes permanent hardening or gets removed because
the underlying gap is now patched.

- **Identity/persistence removal:** permanently remove any attacker-created app registrations, service principals, federated identity credentials, or role assignments identified during investigation — don't just disable, remove, and document what was removed as part of the case file (removal without documentation makes later verification impossible).
- **Mailbox artifacts:** remove attacker-created inbox rules (forwarding, auto-delete) identified via Section 2's Splunk queries.
- **Endpoint remediation:** re-provision affected endpoints from a known-good image rather than attempting to "clean" a potentially-still-compromised machine — this was flagged as the intended approach back in Section 3.5, and eradication is where it actually happens. Live-triage findings (Annex 3a: the specific process, persistence mechanism, Autoruns entries) inform what to look for on other endpoints during Section 3.7.1 pivoting, but the affected machine itself gets rebuilt, not disinfected in place.
- **Credential rotation:** rotate any secrets/certificates the attacker could plausibly have accessed based on the confirmed scope (Key Vault secrets, service principal credentials, shared account passwords) — not just the ones directly tied to the compromised identity, if lateral movement reached shared resources.

---

## 4.3 Baseline Validation (OS & Benchmark-Based)

Before any affected system returns to service, validate its configuration
against a recognized hardening benchmark — **not just "restored to how it
was,"** since "how it was" is what allowed the incident in the first
place. This is a meaningfully different (and stronger) bar than a typical
restore-from-backup check.

| System type | Benchmark | Notes |
|---|---|---|
| Windows endpoints | CIS Benchmark for Windows 10/11 | Validate via Microsoft Security Compliance Toolkit or equivalent GPO/registry comparison against CIS controls |
| macOS endpoints | CIS Benchmark for macOS | Confirm against current OS version's benchmark release — CIS benchmark versions lag OS releases, verify you're checking the right one |
| Linux (Azure-hosted VMs) | CIS Benchmark for the specific distribution (e.g. CIS Ubuntu Linux Benchmark) | Scope to the distro/version actually in use |
| Azure/Entra ID tenant configuration | Microsoft cloud security benchmark and/or CIS Microsoft 365 Foundations Benchmark (for Entra ID-specific controls) | Covers Conditional Access policy strength, privileged role assignment hygiene, legacy auth status — validate against the hardened target state, not the pre-incident state |

For each system/scope, log: benchmark and version used, scan method
(e.g. Microsoft Defender for Cloud's regulatory compliance dashboard for
the cloud benchmark, or a CIS-CAT-style scan for endpoints), pass/fail
findings, and remediation of any deviation before sign-off.

**Explicit call-out:** if root cause (4.1) was, say, legacy auth being
permitted, "baseline validation" here is exactly where that gets closed —
the Entra ID tenant-level check should fail against the benchmark until
that's fixed, and eradication isn't complete until it passes.

---

## 4.4 Patching & Environment Updates

- **OS patching:** confirm all affected endpoints and Azure VMs are current on OS security patches before returning to service — verify via Intune/WSUS compliance status for endpoints, Azure Update Manager for VMs. Don't rely on "should be current" — check actual compliance state per machine.
- **Application patching:** any vulnerable application or software component identified as part of root cause gets prioritized ahead of routine patch cadence.
- **Configuration hardening tied to root cause:** apply the specific fix root cause pointed to — e.g. enforce phishing-resistant MFA if push-bombing/MFA fatigue was the vector, block legacy authentication tenant-wide if that was the bypass mechanism identified in 4.1.
- Track this as a discrete checklist tied to the specific root cause findings, separate from routine patch management — routine patching catches general drift; this checklist confirms the specific gap that enabled this incident is closed.

---

## 4.5 Network Validation

### Bandwidth baseline comparison
Compare current ingress/egress bandwidth utilization against a
pre-incident baseline (e.g. a representative window prior to the
compromise, excluding the incident period itself) — a significant
deviation from baseline after remediation suggests either residual
malicious activity or an incomplete removal, and is reason to hold before
declaring eradication complete.

- **Source:** Azure Network Watcher / NSG flow log analytics, or Splunk if network volume metrics are indexed (extending the Annex 2a approach — the same stats/eventstats pattern used for sign-in and mail-volume anomalies applies directly to bandwidth-by-resource).
- **What "back to baseline" means here:** not just aggregate volume — check that the *pattern* looks normal too (no new unexplained destinations even if total volume looks unremarkable; a small steady exfil trickle can hide inside normal-looking aggregate numbers).

### Firewall rule review
Validate NSG and Azure Firewall rules reflect the intended state, not an
attacker-modified one:

- Confirm no unauthorized rules were added during the compromise window (privilege escalation could have been used to open a rule for persistence or exfiltration — check the Entra ID/Azure audit trail for rule changes, not just the current rule set in isolation).
- Decide the disposition of the temporary blocks added during containment (Section 3.7.2): if the underlying vulnerability is now patched, some temporary blocks may be safe to remove; if the malicious infrastructure is still a live threat, they should be formalized into permanent rules rather than left as an ad hoc containment artifact. Document the decision either way.

---

## 4.6 Comms Check

Confirm the Section 1.5 update cadence is still running through
eradication, not just during the acute containment push — this is the
same check as Section 3.7.5, repeated here because eradication often runs
longer and is where cadence fatigue is most likely to set in.

If severity is being reconsidered as the incident moves from active
compromise toward remediation, that follows the Section 2.6 principle
directly: **downgrade only as investigation narrows, never as a default
because time has passed.** A SEV1 doesn't become SEV2 because eradication
is underway — it becomes SEV2 when the specific facts justifying SEV1 are
no longer true.

---

## 4.7 Validation Criteria — Confirming the Threat Is Actually Gone

This directly closes the open item carried over from Section 3: defining
what "clean" means, rather than declaring eradication complete because
things have gone quiet. All of the following must be true before moving
to Recovery (Section 5):

- [ ] Baseline validation (4.3) passed for every affected system/scope, with all deviations remediated
- [ ] Patching checklist (4.4) complete, specifically including the root-cause-driven items
- [ ] Network validation (4.5) shows bandwidth within baseline pattern and expected volume, and firewall rules reflect a confirmed-clean intended state
- [ ] Section 3.7.1's IOC pivot re-run against current state shows no recurrence
- [ ] A severity-tiered heightened-monitoring window (defined below) has been completed with no new detections — "quiet because we stopped looking" is not the same as "quiet because it's actually resolved"

### Heightened Monitoring Window — by Severity

Monitoring duration and intensity scale with the severity assigned under
Section 2.6, reflecting that a privileged identity compromise carries a
longer plausible dwell/reactivation risk than an isolated low-privilege
finding. Intensity **tapers** within each window rather than holding flat
— this keeps cost and alert-review volume proportionate while still
covering the full duration for a delayed reactivation.

| Severity | Total window | Monitoring cadence within the window |
|---|---|---|
| **SEV1** | 1 quarter (90 days) | Days 1–7: daily review. Days 8–30: weekly review. Days 31–90: biweekly/monthly review with a formal checkpoint at day 30, day 60, and day 90. |
| **SEV2** | 1 month (30 days) | Days 1–7: daily review. Days 8–30: weekly review, with a formal checkpoint at day 30. |
| **SEV3** | 1 week (7 days) | Daily review for the full window, single checkpoint at day 7. |
| **SEV4** | N/A | Handled via normal ticket queue per Section 1.6 — no dedicated heightened-monitoring window. |

**Checkpoint requirement:** each checkpoint (not just the final one) is a
formal go/no-go review, logged in the investigation worksheet — continue
monitoring at current or reduced intensity, escalate back to active
incident status if new findings appear, or close the case. This gives
natural points to align with billing cycles rather than treating the
entire window as one undifferentiated block of time.

**Case status during the window:** the case status field can move to a
distinct "Monitoring" state (rather than staying "Open" or jumping
straight to "Closed") to reflect that active remediation is done but the
window hasn't yet completed — this should be reflected as an available
option on the investigation worksheet's Status field alongside Open /
Contained / Eradicated / Closed / Escalated.

**Recurrence during the window:** any new detection matching the original
IOCs or root cause during the monitoring window reopens the case at its
original severity (not a downgraded one) and restarts evidence
preservation (Section 3.2) for whatever's newly affected — it does not
simply extend the existing window's clock.

Sign-off on this checklist is logged in the investigation worksheet before
Status moves from "Contained"/"Eradicated" toward "Closed."

---

## Open items for Section 5 (Recovery)
- [x] ~~Define the specific length of the heightened-monitoring window~~ — resolved above: severity-tiered (SEV1: 1 quarter, SEV2: 1 month, SEV3: 1 week), tapering intensity with checkpoints at defined intervals
- [ ] Define rollback criteria if a system returned to production shows recurrence during the monitoring window (note: 4.7's "Recurrence during the window" rule sets reopening logic — Section 5 should define the operational rollback steps specifically)
- [ ] Confirm which of the Section 3.7.2 temporary network blocks were formalized (4.5) vs. removed, and carry that decision into Recovery's monitoring plan so reviewers know what's now permanent vs. what's being watched
- [ ] Add "Monitoring" as a formal Status option to the investigation worksheet (currently Open / Contained / Eradicated / Closed / Escalated) to reflect the new tiered-window state
