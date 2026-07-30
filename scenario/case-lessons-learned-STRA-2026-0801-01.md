# Lessons Learned — Case STRA-2026-0801-01 (Filled Example)

> Filled from `lessons-learned-smart-goals.md`. Standing items #6 and #7
> (on-call alert routing, proposed weekend auto-disable) originated from
> this case and were added directly to the master reusable document —
> see that file. This case-specific file captures the per-incident
> findings and the meeting record.

| Case / Ticket # | Document Revision | Last Updated |
|---|---|---|
| STRA-2026-0801-01 | Rev 1.0 | 2026-09-03 by P. Nandakumar |

---

## What Worked / What Didn't

| What worked | What didn't |
|---|---|
| The morning's atypical-travel alert was correctly triaged and documented as a false positive with reasoning per Section 2.5 — this was the *right* call and shouldn't be second-guessed just because a real incident followed later the same day. | The statistical alert that actually caught the attack sat unreviewed for ~17.5 hours — a real, structural gap tied to no 24/7 SOC coverage, not an individual failure. |
| Once confirmed, triage → severity assignment → containment moved fast (~1 hour) — Section 3.3 Path A executed cleanly. | The over-provisioned `Storage Blob Data Reader` role had been sitting on Dana's account since a past project with no periodic access review to catch it. |
| Remote forensic imaging (Annex 3a + Section 3.2) worked as designed for a fully-remote workforce — no delay waiting to physically retrieve the device. | Endpoint re-provisioning had to be deferred two weeks because the affected employee needed her laptop to continue working while traveling — the playbook didn't have a pre-defined interim-compensating-control process for this situation before this case forced one to be improvised. |
| Section 5.2's CI/CD severity-scaling logic worked exactly as designed — confirmed privileged CI/CD access correctly triggered full rebuild rather than restore. | The exposed CI/CD credential in blob storage should arguably have been caught by a secrets-scanning process on the storage account before an attacker ever found it — no such control currently exists. |

---

## Per-Incident Recommendations

### Recommendation 1 — Periodic access recertification for standard-user cloud roles
- **Specific:** Implement quarterly access review for non-privileged Azure/Entra role assignments (Storage, Key Vault, resource-group-scoped roles), not just privileged directory roles.
- **Measurable:** Recertification process documented and first cycle completed within one quarter.
- **Achievable:** Can piggyback on existing Entra ID Access Reviews feature — no new tooling required.
- **Relevant:** Root cause factor #2 (Section 2 of the post-incident report) — this is the single change that would have prevented the CI/CD exposure entirely, independent of the phishing/token-theft vector.
- **Time-bound:** First review cycle within one quarter of this case's closure.
- **Owner:** Marcus Ito (Technical Lead)
- **Playbook section affected:** Section 1 (Preparation) — add as a standing preventive control, not just a post-incident fix.

### Recommendation 2 — Secrets scanning on shared storage accounts
- **Specific:** Deploy automated secrets-scanning (e.g., against common patterns for connection strings, service principal secrets, API keys) on shared/ops storage accounts, alerting when a credential-shaped string is detected in newly uploaded content.
- **Measurable:** Scanning deployed on `stra-ops-assets` and equivalent shared storage accounts; test detection against a known-pattern sample file.
- **Achievable:** Available via existing Azure/Defender for Cloud capability or a lightweight custom scanner — evaluate both.
- **Relevant:** Would have caught `pipeline-deploy-config.json` sitting exposed before an attacker ever found it — a preventive control the incident's timeline shows was completely absent.
- **Time-bound:** Within six weeks.
- **Owner:** Marcus Ito
- **Playbook section affected:** Section 1 (Preparation) — new standing tooling recommendation.

### Recommendation 3 — Define an interim-compensating-control process for delayed endpoint re-provisioning
- **Specific:** Document a standard process for when an affected employee's device can't be immediately rebuilt (travel, business need) — what interim monitoring/restrictions apply, and what the maximum acceptable delay is before rebuild is mandatory regardless of business impact.
- **Measurable:** Process documented and added to Section 4.2 as a named exception path, not an improvised one-off.
- **Achievable:** Documentation task, informed directly by what was actually done in this case.
- **Relevant:** This case required improvising this decision in real time — a documented process would have made it faster and more defensible.
- **Time-bound:** Within one month.
- **Owner:** Priya Nandakumar
- **Playbook section affected:** Section 4.2 (Eradication — removal actions).

*(Standing Recommendations #6 and #7 — on-call alert routing and the
proposed weekend auto-disable policy — also originate from this case
and are tracked in the master `lessons-learned-smart-goals.md` document
rather than duplicated here, since they're general-purpose fixes, not
one-off items.)*

---

## Lessons Learned Meeting Record

| Field | Value |
|---|---|
| Date held | 2026-09-05 |
| Attendees | Priya Nandakumar, Marcus Ito, Renata Alvarez, Jordan Blake, David Chen, Michael Torres |
| Facilitator | Priya Nandakumar |
| Recommendations approved | #1 (access recertification), #2 (secrets scanning), #3 (interim compensating control process), standing #6 (on-call routing) |
| Recommendations deferred (with reason) | Standing #7 (weekend auto-disable) — deferred pending Michael Torres's review of the business-disruption tradeoff; revisit at next security steering meeting |
| Next review date | 2026-10-05 |
