# Incident Response Playbook — Section 5: Recovery

> **Scenario:** Unauthorized access / lateral movement, Entra ID-native
> Azure environment, fully remote workforce. Recovery here covers moving
> systems back to production, restarting CI/CD, and the monitoring/rollback
> plan that carries forward from Section 4.7's tiered monitoring windows.
>
> **CI/CD restoration policy (5.2) is finalized** — restore pipelines,
> runners, and artifacts from backup/snapshot where the restore point
> predates confirmed compromise; rebuild repository systems (JFrog/Nexus
> or equivalent) fresh rather than restoring them; scale toward full
> rebuild across the board when compromised-account access or confirmed
> attacker activity reached privileged CI/CD functions. See 5.2 for the
> full decision framework.

---

## 5.1 Criteria for Returning Systems to Production

A system is eligible to return to production only when **all** of the
following are true — this is the recovery-specific version of Section
4.7's eradication checklist, restated as a go/no-go gate rather than a
process checklist:

- [ ] Section 4.7's eradication validation checklist is fully passed for this specific system (baseline validation, patching, network validation, IOC pivot clean)
- [ ] The system was re-provisioned from a known-good image (endpoints) or rebuilt/redeployed from verified-clean infrastructure-as-code (cloud resources), per Section 4.2 — not "cleaned" in place
- [ ] Credentials/secrets accessible to or by this system have been rotated per Section 4.2, and the new credentials are confirmed working before cutover
- [ ] The system is included in the Section 4.7 tiered monitoring window appropriate to the incident's assigned severity — recovery does not exit monitoring, it enters the tapering schedule already defined
- [ ] Legal/Communications sign-off obtained if this system's recovery is tied to a notification obligation already in flight (Section 3.1 / the worksheet's Notification Procedure section) — don't let a technical "ready" get ahead of a legal "cleared to restore"

**Sequencing principle:** restore in order of business criticality
*constrained by* confirmed-clean status — a highly critical system that
hasn't cleared 4.7 doesn't jump the queue ahead of a less-critical one
that has. Being important doesn't substitute for being verified.

---

## 5.2 Restoration Sequencing — CI/CD Pipelines & Production

> **Research complete.** This section now reflects a finalized
> restore-vs-rebuild policy for CI/CD components, driven by two factors:
> what kind of asset it is, and how deep the confirmed compromise actually
> reached. The general ordering criteria (control-plane first, secrets
> next, etc.) still apply and are unchanged below.

### Decision criteria for ordering restoration

1. **Control-plane / identity dependencies first.** Anything downstream depends on Entra ID and Azure RBAC being confirmed clean and hardened (Section 4.3's tenant-level baseline validation) — nothing else should restart until that's actually signed off, since restoring application infrastructure on top of a still-uncertain identity layer just recreates the exposure.
2. **Secrets and credential stores next.** Key Vault (or equivalent) access and the rotated credentials from Section 4.2 need to be confirmed working *before* anything that depends on them (build agents, service connections, deployment targets) is restarted — a pipeline that comes back online and immediately fails or, worse, succeeds using a not-actually-rotated credential, is a bad outcome either way.
3. **Build/CI infrastructure before deployment/CD infrastructure.** Confirm the systems that produce artifacts (build agents, source control integration, artifact repositories) are clean and operating correctly before re-enabling the systems that ship those artifacts to production — this avoids a scenario where a compromised or misconfigured build stage pushes something bad through an otherwise-clean deployment pipeline.
4. **Lowest-blast-radius production targets before highest.** Where a canary, staging, or lower-tier production environment exists, restore and observe there first before cutting over the highest-criticality/highest-exposure production targets — this gives the Section 4.7 monitoring signal a chance to catch a problem before it's tenant-wide again.
5. **Business-critical-path systems last among "equally clean" candidates**, specifically because they're the most disruptive to roll back if something goes wrong — prefer proving the recovery process on lower-stakes systems first.

### Restore-vs-rebuild policy, by asset type

**Pipelines, runners, and artifacts — restore from backup/snapshot where possible.**
These are treated as recoverable rather than assumed-poisoned by default,
which keeps recovery time reasonable — but two conditions gate this:

- **The restore point must predate the earliest confirmed attacker
  activity** established in the incident timeline (see the Timeline
  Template's dwell-time summary). Restoring "the most recent backup"
  without checking it against the confirmed compromise start time risks
  restoring a system that already contains the compromise — this is the
  single most important check in this subsection, and it's the one most
  likely to be skipped under time pressure.
- **Every restored component still passes Section 4.3 baseline
  validation** before reconnection — restoring from backup is a shortcut
  on rebuild time, not a shortcut on the validation bar. A clean-looking
  snapshot still gets checked, not trusted by virtue of being a backup.
- **Artifacts specifically** get an integrity check beyond "restored
  successfully" — hash comparison against known-good build records, or
  provenance verification (see the SLSA reference from prior research) —
  before anything downstream is allowed to consume them. A backup can
  faithfully restore a tampered artifact; restoration alone doesn't prove
  integrity.

**Repository systems (JFrog Artifactory, Nexus, or equivalent) — rebuild
new, not restored from backup.**
These sit in a different risk category: they're the trust root for
everything pipelines and deployments subsequently consume, so a
compromised or even *possibly*-compromised repository poisons everything
downstream of it. Restoring one from backup risks carrying forward a
malicious injected feed/proxy entry, an embedded credential, or an
already-tampered artifact — the exact failure mode Section 4.2's "rebuild,
don't clean" principle exists to prevent, and it applies with extra force
here given the blast radius. Build fresh, validate against Section 4.3,
and only then selectively re-import specific artifacts that have
individually passed the integrity check above — not a wholesale repo
restore.

### Severity-scaled interaction — how aggressively to apply the above

The restore-vs-rebuild call within "pipelines/runners/artifacts" isn't
uniform either — it scales with two factors, consistent with the
severity-driven logic used throughout this playbook:

| Factor | Lighter-touch signal | Heavier-touch signal |
|---|---|---|
| **Compromised account's access level within CI/CD-connected systems** | Standard/limited access — couldn't reach pipeline definitions, service connections, or repo admin functions | Privileged access — service connection credentials, pipeline-admin, or repo-admin-level access was reachable by the compromised identity |
| **Confirmed attacker actions-on-objective within CI/CD scope** (per Section 3.7.1 IOC pivot and the incident timeline) | No confirmed attacker activity actually reached CI/CD systems — access was theoretically possible but not exercised | Confirmed activity: pipeline definitions modified, artifacts published/replaced, build agents accessed, or repo contents altered |

**If either heavier-touch condition is true, treat the entire CI/CD chain
— including pipelines and runners, not just repository systems — as
requiring full rebuild rather than restore-with-validation.** The
lighter-touch restore path is only appropriate when both factors land on
the lighter-touch side. This mirrors the same principle behind the
worksheet's Privileged Scope flag (Section 2.6) and the Path B containment
logic (Section 3.3) — access level and confirmed impact, not just asset
type, determine how much trust a system is given back.

**Self-hosted vs. platform-hosted runners:** platform-hosted/ephemeral
runners (Microsoft-hosted Azure Pipelines agents, GitHub-hosted runners)
are rebuilt automatically on every job by the platform and are largely
out of scope for this decision — the restore-vs-rebuild question mainly
applies to **self-hosted runners**, where persisted attacker access (an
implanted script, modified startup task, or planted credential) can
survive across jobs.

### Remaining implementation placeholders
- [ ] Confirm the actual backup/snapshot retention window for pipelines/runners/artifacts is long enough to reliably predate a confirmed compromise start date — if backups only go back a few days and dwell time turns out longer, this policy has no valid restore point to use, and full rebuild becomes the default outcome
- [ ] Document the specific integrity-check method for artifacts (hash source of truth, signing/provenance tool) once selected
- [ ] Confirm current self-hosted runner inventory, if any exist, since the runner-specific restore/rebuild decision above only applies to those

---

## 5.3 Monitoring Plan Post-Recovery

This carries forward directly from Section 4.7 — recovery does not start
a new monitoring clock, it's the phase during which the tiered window
defined there actually runs:

| Severity | Window | Cadence |
|---|---|---|
| SEV1 | 90 days | Daily (days 1–7) → weekly (days 8–30) → biweekly/monthly with checkpoints at day 30/60/90 |
| SEV2 | 30 days | Daily (days 1–7) → weekly through day 30, checkpoint at day 30 |
| SEV3 | 7 days | Daily, checkpoint at day 7 |

**Recovery-specific addition:** in addition to the IOC/detection-based
monitoring already defined in 4.7, recovery adds **functional and
performance monitoring** for restored systems specifically — confirm
restored systems are not just "clean" but also behaving normally
(expected error rates, expected latency, expected resource utilization).
A system that's security-clean but functionally broken is still a failed
recovery, and distinguishing "attack recurrence" from "we broke something
during rebuild" matters for how you respond to an anomaly during the
window — they call for different actions.

---

## 5.4 Rollback Plan

If a system shows recurrence or a new anomaly during its monitoring
window:

1. **Immediate:** re-isolate the specific affected system (Section 3.3-style containment action, scoped narrowly) — do not treat a single-system recurrence during monitoring as an automatic full-environment rollback.
2. **Assess:** determine whether the anomaly matches the original incident's IOCs/root cause (→ reopens the case at original severity per Section 4.7's recurrence rule) or is an unrelated new issue (→ handled through normal Section 2 triage as a distinct event).
3. **Rollback trigger:** if the recurrence is confirmed related to the original incident, that specific system rolls back to its last known-clean state (the rebuilt image/IaC deployment from Section 4.2 remains the rollback target — not a further-back backup that predates the rebuild, since that could reintroduce the original vulnerability rather than the hardened state).
4. **Scope check:** re-run Section 3.7.1 IOC pivoting focused on what's changed since the original clearance — did this system's recurrence come with any sign of broader reach, or is it isolated?
5. **Do not silently extend the monitoring window** in place of an actual rollback decision — per 4.7, recurrence reopens the case; it doesn't just add time to the existing clock without a formal reassessment.

---

## 5.5 Formalizing Temporary Network Controls

Closes the Section 4.5/3.7.2 open item: for each temporary containment
block still in place at the point of recovery, make an explicit
disposition decision rather than letting it persist by default:

- **Formalize as permanent:** if the blocked infrastructure remains a known threat or the rule represents a hardening improvement worth keeping regardless of this specific incident
- **Remove:** if the block was purely incident-specific and the underlying vulnerability it was compensating for is now patched (per Section 4.4)

Log the disposition and reasoning for each — an unreviewed temporary rule
left in place indefinitely (or removed without checking) is exactly the
kind of small gap that becomes a Section 1 Preparation finding in a future
incident's lessons-learned.

---

## 5.6 Stakeholder Recovery Communication

- Internal: status update marking transition from active
  remediation to monitoring, per the Section 1.5 cadence — this is a
  natural point to step the update frequency down, since the incident is
  no longer in active containment/eradication.
- Client-facing (if applicable): coordinate with Communications Lead and
  Legal before any "resolved" or "systems restored" language goes out
  externally — recovery entering the monitoring window is not the same
  claim as the incident being fully closed, and those should not be
  conflated in external messaging even if internally the distinction
  feels academic.

---

## Open items for Section 6 (Post-Incident Activity)
- [x] ~~Complete the CI/CD-specific research flagged in 5.2~~ — resolved above: restore-vs-rebuild policy by asset type, gated by restore-point timing and severity-scaled by access level + confirmed impact
- [ ] Confirm whether canary/staged production rollout is available in the current deployment setup (5.2) — if not, this becomes a Preparation-phase (Section 1) recommendation to carry into Post-Incident lessons learned
- [ ] Timeline reconstruction (Section 6) should note where recovery sequencing decisions were made and why, since "why we restored X before Y" is exactly the kind of detail that's hard to reconstruct after the fact if it isn't captured in the moment
