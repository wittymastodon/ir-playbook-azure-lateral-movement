# Incident Response Playbook — Section 3: Containment

> **Scenario:** Unauthorized access / lateral movement, Entra ID-native
> Azure environment, fully remote workforce (no physical office network).
> Containment here spans two layers that need different handling: the
> **identity layer** (Entra ID — accounts, tokens, roles, service
> principals) and the **endpoint/resource layer** (remote employee laptops,
> Azure VMs). Evidence preservation requirements differ significantly
> between the two, and are addressed before any containment action that
> could destroy evidence.

---

## 3.1 Legal Escalation — Trigger Fix (per Section 2.7 counsel review)

Section 1.3's escalation table now triggers Legal/Privacy Liaison
involvement immediately on any SEV1 assignment stemming from confirmed
privileged identity compromise (Section 2.6, items 1–2) — **not**
contingent on confirmed data access, as the table previously read. In
practice, this means: **the moment a containment decision is being made
for a privileged-role compromise, Legal has already been notified or is
being notified in parallel** — containment and legal escalation happen
concurrently, not sequentially. Do not wait on a containment decision to
loop in Legal, and do not wait on Legal to begin evidence preservation
(Section 3.2) — those two things run in parallel by design.

---

## 3.2 Evidence Preservation & Forensic Imaging

> **This section runs before Sections 3.3–3.4.** The single most common
> mistake in a fast-moving containment response is disconnecting a
> network cable, disabling a VM, or powering off a laptop before capturing
> evidence — at which point volatile evidence (RAM contents, active
> network connections, running processes) is gone permanently. **No
> system is powered off, deallocated, or hard-disconnected from network
> until the applicable imaging step below is either completed or
> explicitly waived by the Technical Lead with reasoning logged.**

### 3.2.1 Order of volatility (why sequence matters)

Capture evidence in this order — most volatile first, per RFC 3227
principles:

1. System time/date, logged-in users, running processes, active network connections (live triage — fastest, do this first regardless of what comes next). **For Windows endpoints, use the live-triage toolkit (TCPView, Process Explorer, Autoruns, Process Monitor) detailed in Annex 3a** to identify suspicious processes and their network destinations before anything is touched further; **capture network traffic (Wireshark/tcpdump, also in Annex 3a)** in parallel, since active connections are themselves volatile evidence that a later disk image won't reconstruct.
2. RAM / memory contents
3. Disk contents (full forensic image)
4. Then, and only then: network isolation, disconnection, or power-off

Steps 1–3 must happen while the system is still running. Powering off
before memory capture means step 2 is permanently lost — there is no
recovering it afterward.

### 3.2.2 Imaging by target type

**Windows endpoints (primary case — remote employee laptops)**
- Live triage first if the endpoint is reachable and responsive: capture running processes, active network connections (`netstat`, plus the toolkit in Annex 3a), and logged-in sessions before anything else
- **Memory capture:** FTK Imager's "Capture Memory" function (outputs a `.mem` file) or EnCase's live RAM acquisition. Do this before disk imaging — RAM is more volatile.
- **Disk image:** FTK Imager or EnCase, producing an `.E01` (EnCase Evidence File) image, which preserves a built-in hash (MD5/SHA-1) for chain-of-custody verification. Record the hash immediately after imaging completes and again after transfer to storage — a hash mismatch means the image is no longer defensible as evidence.
- **Remote-workforce note:** since there's no office network to physically retrieve a machine from, imaging is either done via a remote forensic agent (EnCase Enterprise / FTK's remote acquisition capability, if licensed and deployed) or by having the employee ship the physical device under documented chain of custody. Decide which path applies *before* an incident occurs — this is a Section 1 (Preparation) gap to close if it hasn't been already.
- Only after memory + disk imaging is complete: isolate from network (disable the network adapter / revoke VPN access) or power off per the Technical Lead's containment decision.

**macOS endpoints**
- Memory capture on macOS is materially harder than Windows due to System Integrity Protection (SIP) and, on Apple Silicon, additional platform security restrictions — flag this as a known tooling limitation rather than assuming parity with the Windows process. Confirm current EnCase/FTK Imager macOS memory-capture support against the specific hardware (Intel T2 vs. Apple Silicon) before relying on it.
- **Disk image:** Target Disk Mode (Intel Macs) or equivalent Apple Silicon procedures (which differ significantly — Apple Silicon does not support classic Target Disk Mode the same way; verify current tooling support, e.g. Apple Configurator-based approaches, before the day you need it) — connect to a forensic workstation and image via FTK Imager or EnCase, same `.E01` output and hashing discipline as Windows.
- If full memory/disk imaging isn't achievable on the affected hardware in a reasonable window, live triage data (Section 3.2.1, step 1) plus available log exports become the primary evidence — document this limitation explicitly in the case file rather than silently having a thinner evidence set than the Windows cases.

**Linux systems (Azure-hosted Linux VMs, if in scope)**
- Memory capture via a tool such as LiME (Linux Memory Extractor) if the situation warrants it and the tool is pre-staged — this is not always standard-issue in an EnCase/FTK-centric shop, so confirm availability during Preparation, not mid-incident.
- Disk imaging via FTK Imager's Linux-compatible mode, EnCase, or `dd`/`dc3dd` to a write-protected destination if the primary tools aren't available for the specific distribution.
- For Azure-hosted Linux VMs specifically, see the cloud resource process below — an Azure disk snapshot may be the more practical primary step, with local imaging as a secondary/verification step if deeper forensics are warranted.

**Azure VMs (cloud resource layer)**
- Primary method: **Azure disk snapshot to an isolated resource group** (per the jump-kit process referenced in Section 1.4) — this is the cloud equivalent of a disk image and should happen before deallocating or deleting the VM.
- **Important limitation:** a disk snapshot captures disk state, not memory. If the VM is still running and memory-resident evidence matters (e.g. an in-memory implant with no disk artifact), a guest-level memory capture must happen *before* the snapshot/deallocation — this requires tooling already present on the VM or rapid deployment of a memory-capture agent, which is much harder to do cleanly mid-incident than to have pre-staged. Flag this as a Preparation-phase gap if it isn't already covered.
- Record the snapshot's resource ID, timestamp, and the identity that initiated it as part of the evidence log — this is the cloud equivalent of a chain-of-custody hash.

### 3.2.3 Chain of custody

Every image (endpoint or cloud) gets logged with: what was imaged, method/tool used, hash value (where applicable), who performed the imaging, and timestamp. **Assign each item a case-scoped Evidence ID at the moment of logging** — format `EVD-001`, `EVD-002`, etc., incrementing per item within the case. This ID is what gets referenced identically in the investigation worksheet, the incident timeline, the post-incident report, and any insurance/legal package — a single evidence item should carry the same ID everywhere it's referenced, rather than each downstream document inventing its own description of the same artifact. This maps directly to the **Evidence & Chain of Custody** section of the investigation worksheet already in use — use that form to capture this in real time rather than reconstructing it afterward.

### 3.2.4 Analysis happens on copies, never on originals

Once imaging is complete, all investigative analysis is performed on the
forensic copy (or a working copy of it) — the original image or the
now-contained live system is not touched further except by the Technical
Lead for verification purposes. This preserves the original's evidentiary
integrity if the incident ever proceeds to legal action, law enforcement
referral, or insurance claim review.

---

## 3.3 Entra ID Containment Decision Tree

> Applies once evidence preservation (3.2) is underway or complete for any
> in-scope endpoint tied to the compromised identity. Identity-layer
> containment can often proceed in parallel with endpoint imaging, since
> revoking a token doesn't require touching the physical device.

**Step 1 — What is compromised?**
- **A standard (non-privileged) user account** → go to Path A
- **An account holding a privileged role** (Global Administrator, Privileged Role Administrator, or any role with directory-write capability) → go to Path B
- **A service principal / app registration / managed identity** → go to Path C
- **Scope is unclear or spans multiple privileged identities, or Conditional Access policy itself was tampered with** → go to Path D

**Path A — Standard user account**
1. Revoke all active sessions/refresh tokens for the account (immediate, low-disruption, buys time without alerting a possibly-still-active attacker via an account lockout notice)
2. Force password reset
3. Review and, if needed, remove any role assignments or app consents granted during the suspected compromise window
4. Do **not** disable the account outright unless there's evidence of ongoing active use — an unnecessary disable can tip off an attacker faster than a silent token revocation, and disrupts the legitimate user

**Path B — Privileged role account**
1. Revoke all active sessions/refresh tokens immediately
2. **Disable the account** (not just revoke tokens) — the privilege level here means the cost of continued access outweighs the disruption
3. Force password reset via an out-of-band method (not through a channel the compromised account could have influenced, e.g. don't rely solely on a reset email flow if mailbox rules were tampered with — see Section 2.3 IOCs)
4. Immediately audit every directory change made under this identity during the suspected compromise window (role assignments, app registrations, CA policy edits, new credentials) — assume every one is attacker-initiated until proven otherwise
5. Evaluate whether a break-glass Global Admin account needs to be activated to perform remediation, since the compromised admin's own access is now untrusted
6. This path triggers the Section 3.1 Legal escalation concurrently — do not sequence this after containment

**Path C — Service principal / app registration / managed identity**
1. Identify and revoke the specific malicious credential (client secret, certificate, or federated identity credential) rather than deleting the entire app registration where possible — deletion can break legitimate dependent workloads and also destroys evidence of what the credential was
2. Revoke any OAuth consent grants tied to the compromised app
3. Review what the app's granted permissions actually allowed access to — this defines the scope of what needs investigating downstream, not just what needs containing now
4. If the app/service principal itself was purpose-built by the attacker for persistence (not a legitimate app that was abused), disable it entirely and preserve its configuration (permissions, credentials metadata, creation timestamp) as evidence before removal

**Path D — Broad/tenant-scope compromise or Conditional Access tampering**
1. Activate break-glass Global Administrator access (per Section 1.4) — assume normal privileged accounts are untrustworthy until individually cleared
2. Review and, if necessary, revert recent Conditional Access policy changes to a known-good state
3. Consider a temporary tenant-wide restriction (e.g. blocking legacy auth entirely if not already enforced, tightening sign-in risk policies) as a broad stopgap while individual identities are triaged via Paths A–C
4. Engage Microsoft support (Section 1.3 external escalation) if the scope suggests tenant-configuration-level compromise beyond what your own team can fully scope
5. This is the highest-disruption path — Executive Sponsor sign-off (Section 1.2) is required before broad tenant-wide restrictions go into effect, given the operational impact to legitimate users

---

## 3.4 Short-Term Containment Actions (summary reference)

| Action | Disruption level | Use when |
|---|---|---|
| Revoke sessions/refresh tokens | Low | First response for any confirmed compromise, virtually always done immediately |
| Force password reset | Low–Medium | Paired with token revocation for any confirmed account compromise |
| Disable user account | Medium–High | Privileged accounts (Path B), or standard accounts with evidence of ongoing active attacker use |
| Revoke app/service principal credential | Low–Medium | Confirmed malicious credential on an otherwise-legitimate app |
| Disable app/service principal entirely | Medium | App was purpose-built for the attack, not a legitimate app abused |
| Isolate endpoint from network | Medium | After imaging (3.2) is complete or waived, for any endpoint tied to a confirmed compromise |
| Tenant-wide Conditional Access restriction | High | Path D scenarios only, with Executive Sponsor sign-off |

## 3.5 Long-Term Containment Actions
- Rotate credentials/secrets tenant-wide if broad service-principal compromise is confirmed, not just the specific one identified
- Re-provision affected endpoints from known-good images rather than "cleaning" a potentially-still-compromised machine (ties into Eradication, Section 4)
- Review and tighten Conditional Access policies that allowed the initial access vector (e.g. enforce phishing-resistant MFA, block legacy auth tenant-wide if not already enforced)
- Extend log retention/export configuration if the Section 2.4 retention gap (30-day native Entra ID retention) contributed to investigation difficulty

## 3.6 Decision Criteria: Contain Now vs. Observe/Gather Intel

Default posture is **contain now** for anything reaching SEV1 or SEV2
(Section 1.6) — the exception, observing briefly before acting, is only
justified when:
- The attacker's full scope/persistence mechanisms aren't yet understood well enough that immediate containment would tip them off to burn evidence or trigger a scorched-earth response (e.g. mass deletion) before you've captured what you need
- Law enforcement or Legal has specifically requested a short observation window for evidentiary reasons
- The decision to briefly observe rather than immediately act is made by the IC, logged with reasoning and a defined time-box, not left open-ended

In this scenario (Entra ID identity compromise), the "observe" case is
narrower than it would be in, say, a slow-moving data exfiltration
scenario — identity-layer containment actions like token revocation are
low-disruption and largely invisible to the attacker, so there's rarely a
good reason to delay them even during a broader observation window on
other fronts.

---

## 3.7 Scope Validation & Containment Verification

> This section closes the loop between "we imaged and contained what we
> knew about" and "we confirmed that's the whole incident." Skipping this
> is how a second, quieter foothold survives a response that looked
> complete. Do this before declaring containment done — not as a Section 4
> afterthought.

### 3.7.1 IOC pivoting across the environment

Every indicator confirmed during imaging and traffic analysis (Section 3.2,
Annex 3a) — source/destination IPs, domains, file hashes, process names,
user agents, device IDs — gets searched against the **rest** of the
environment, not just the systems already known to be affected.

- **In Splunk:** re-run the relevant Annex 2a queries (or ad hoc searches
  built from the specific IOCs just confirmed) against the full index
  range, not filtered to the already-known-affected user/system. A
  compromised-account IOC search should span all users; a malicious-IP
  search should span all sign-in and network logs tenant-wide.
- **In Entra ID:** check sign-in logs for the confirmed malicious source
  IP(s) against every account, not just the one already contained — an
  attacker who tested credentials broadly before settling on one account
  will show up here.
- **On endpoints:** if a specific process name, hash, or persistence
  mechanism was confirmed via the Annex 3a toolkit, that becomes a
  targeted sweep item across other endpoints (via EDR if deployed, or a
  targeted Autoruns/Procmon check on any endpoint sharing risk factors
  with the confirmed one — e.g. same team, same recent access pattern).

**This step can surface new SEV1/SEV2 findings.** If it does, those follow
the same triage (Section 2.2) and severity assignment (Section 2.6)
process as the original detection — don't treat a pivot-discovered finding
as automatically lower priority just because it was found via investigation
rather than an original alert.

**Sign-off requirement:** containment is not marked complete in the
investigation worksheet's Status field until IOC pivoting has been run and
its results (clean, or new findings opened as linked cases) are logged.

### 3.7.2 Network-layer containment of identified ingress/egress points

Confirming a malicious IP in traffic analysis is not itself a containment
action — it has to translate into an actual block. This was a gap in the
Section 3.3 decision tree, which covered identity-layer actions but not
network-layer response to IOCs surfaced by Annex 3a:

- **Entra ID Conditional Access — named locations block:** add the
  confirmed malicious source IP(s)/ranges to a Conditional Access named
  location configured to block sign-in, rather than relying solely on the
  identity-layer actions in Path A/B/C. This closes the door for that
  source even if a different, not-yet-identified credential is used from
  the same infrastructure.
- **NSG / Azure Firewall rules:** for Azure-hosted resources, add explicit
  deny rules for the confirmed malicious IPs/ranges at the NSG or Azure
  Firewall level, scoped to the affected resource group at minimum, or
  tenant-wide network security policy if the exposure is broader.
- **Sequencing note:** network-layer blocking can and should happen in
  parallel with the identity-layer actions in 3.3 — it is not a substitute
  for revoking tokens/disabling accounts, and vice versa. Relying on an IP
  block alone is fragile (attacker infrastructure is often disposable);
  relying on identity actions alone leaves the door open to the same
  infrastructure being reused against a different or newly-created
  credential.

### 3.7.3 Verification that containment actions actually took effect

An executed containment action is not the same as a confirmed outcome.
For each action taken in 3.3–3.4 and 3.7.2, verify:

| Action taken | Verification step |
|---|---|
| Revoked sessions/tokens | Query sign-in logs for the identity post-action; confirm no further successful authentication using the revoked session |
| Disabled account | Confirm account status in Entra ID directly; confirm any subsequent sign-in attempts show as blocked, not successful |
| Revoked/disabled app credential | Confirm the credential no longer appears as valid; check for any token issuance attempts post-revocation |
| Conditional Access named-location block | Test (or confirm via logs) that a sign-in attempt from the blocked range is actually denied, not silently passing through a misconfigured policy |
| NSG/Azure Firewall deny rule | Confirm rule is active and correctly scoped — a rule added to the wrong NSG or with an incorrect priority order relative to existing allow rules will not actually block anything |

**Log the verification, not just the action**, in the investigation
worksheet — "revoked tokens" and "revoked tokens, confirmed no further
sign-in activity as of [timestamp]" are different levels of assurance, and
the case file should reflect which one actually happened.

### 3.7.4 Evidence preservation for network traffic data

The traffic evidence that drove this section (NSG flow logs, packet
captures, Splunk-indexed network data) gets the same chain-of-custody
treatment as endpoint images — exported and hashed if it lives in a
system with a retention clock shorter than the investigation is likely to
run (see the Section 2.4 native log retention caveat, which applies here
too). Don't leave this data sitting in a short-retention source and
assume it'll still be there when the case file is finalized.

### 3.7.5 Stakeholder communication check

Confirm the Section 1.5 update cadence (every 30 minutes during active
SEV1) is actually running concurrently with the work in this section — a
hands-on-keyboard containment and validation effort is exactly the
situation where comms cadence quietly lapses. This is a process check, not
a technical one, but it belongs in this section precisely because it's
easy to forget while focused on 3.7.1–3.7.4.

---

## Open items for Section 4 (Eradication)
- [ ] Define validation criteria confirming a re-provisioned endpoint or reset identity is actually clean, not just quiet
- [ ] Address the remote-forensic-imaging tooling gap flagged in 3.2.2 (EnCase Enterprise / FTK remote agent availability) as a Preparation-phase prerequisite if not already resolved
- [ ] Address the Azure VM memory-capture-before-snapshot gap flagged in 3.2.2 as a Preparation-phase prerequisite
