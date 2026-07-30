# Incident Response Playbook — Section 2: Detection & Analysis

> **Scenario:** Unauthorized access / lateral movement in an Entra
> ID-centric Azure environment. Detection here leans heavily on identity
> telemetry (sign-in logs, audit logs, risky-user signals) rather than
> endpoint or network telemetry, because the attacker's primary movement
> mechanism is abusing tokens, roles, and service principals — not hopping
> between machines on a LAN.

---

## 2.1 Detection Sources

| Source | What it surfaces | Priority |
|---|---|---|
| **Entra ID Protection (risky sign-ins / risky users)** | Anomalous sign-in patterns: impossible travel, unfamiliar sign-in properties, leaked credentials, anonymous IP, token replay | Primary |
| **Entra ID Sign-in logs** | Every authentication attempt — success/failure, location, device, application, conditional access result | Primary |
| **Entra ID Audit logs** | Directory changes: role assignments, app registrations, service principal creation, Conditional Access policy edits, consent grants | Primary |
| **Microsoft Sentinel (or equivalent SIEM)** | Correlated alerts across Entra ID, Azure resources, and connected data sources; custom detection rules | Primary |
| **Microsoft Defender for Cloud / Defender for Identity** | Resource-level threat detection (e.g. anomalous resource access, suspicious Key Vault access, exposed secrets) | Primary |
| **Unified Audit Log (Microsoft 365)** | Mailbox access, OAuth consent activity, SharePoint/Teams data access — relevant once an identity is confirmed compromised | Secondary |
| **User report** | Employee reports unexpected MFA prompt, unfamiliar sign-in notification, or suspicious activity | Secondary but high-value — often the earliest signal |
| **Third-party notification** | Threat intel vendor, law enforcement, or a partner org flags credentials for sale/leaked, or reports anomalous activity originating from your tenant | Secondary |

**Note on signal quality:** Entra ID Protection's risk detections are
probabilistic, not deterministic — "risky sign-in" is a starting point for
triage, not a confirmed incident. Treat it as the trigger for the triage
questions below, not as a conclusion.

---

## 2.2 Initial Triage Questions

When a detection fires, the first responder works through these before
anything else — this is a 10–15 minute exercise, not a full investigation:

1. **What fired?** Which specific alert/signal, and what is it designed to detect? (Don't skip this — knowing what a detection actually measures prevents both false urgency and false reassurance.)
2. **Who/what is involved?** Which user account, service principal, or managed identity? What's its normal privilege level and normal usage pattern?
3. **When?** Timestamp of the triggering event, and — critically — how long ago, since Entra ID risk detections can lag real-time by minutes to hours depending on detection type.
4. **Where from?** Source IP, location, device — does it match the user's normal pattern? Is it a known VPN/corporate egress point, or genuinely anomalous?
5. **How confident is the signal?** Is this a high-confidence detection (e.g. credentials found in a verified breach dump) or a heuristic one (e.g. "atypical travel," which has a real false-positive rate for users who travel or use VPNs)?
6. **What's the account's privilege?** A risky sign-in on a standard user account and a risky sign-in on an account with an active Global Administrator or Privileged Role Administrator assignment are different severities before any other fact is known (see 2.6).
7. **Has anything happened since?** Check sign-in logs and audit logs for activity by this identity *after* the triggering event — this is often the difference between "flagged and nothing followed" and "active incident."

---

## 2.3 Indicators of Compromise (IOCs) to Look For

Organized by what stage of the attack they typically indicate. Each IOC is
tagged with its closest MITRE ATT&CK (Enterprise) technique ID — mappings
are a best fit for a cloud identity scenario and should be spot-checked
against the current version at attack.mitre.org before publishing, since
sub-technique IDs get revised periodically.

**Initial access / credential compromise**
- Sign-in from anomalous ASN/geolocation inconsistent with user's history `[T1078.004 – Valid Accounts: Cloud Accounts]`
- Sign-in with a new, unrecognized device or user agent immediately following a successful MFA challenge (may indicate MFA fatigue/push-bombing or token theft) `[T1621 – MFA Request Generation; T1550.001 – Use Alternate Authentication Material: Application Access Token]`
- Sign-in success following a burst of failed attempts (password spray success) `[T1110.003 – Brute Force: Password Spraying]`
- Use of legacy authentication protocols (which bypass Conditional Access/MFA) where they should be blocked `[T1556.006 – Modify Authentication Process: Multi-Factor Authentication]`
- Phishing-delivered malware harvesting cached browser session tokens/cookies — MFA is never bypassed, the resulting authenticated session is stolen *after* successful auth `[T1566.002 – Phishing: Spearphishing Link; T1204.002 – User Execution: Malicious File; T1539 – Steal Web Session Cookie]` *(added following Case STRA-2026-0801-01 — see Lessons Learned)*

**Privilege escalation / persistence**
- New role assignment to a user or service principal outside change-management process, especially Global Administrator, Privileged Role Administrator, or any custom role with `Microsoft.Authorization/roleAssignments/write` `[T1098.003 – Account Manipulation: Additional Cloud Roles]`
- New app registration or service principal created, particularly with broad API permissions (e.g. `Directory.ReadWrite.All`, `Mail.Read`) or admin-consented permissions `[T1136.003 – Create Account: Cloud Account]`
- New Conditional Access policy created, disabled, or modified — especially exclusions added for specific users/locations `[T1556.009 – Modify Authentication Process: Conditional Access Policies]`
- New credential (client secret or certificate) added to an existing application or service principal `[T1098.001 – Account Manipulation: Additional Cloud Credentials]`
- New federated identity credential added to an app registration (a common stealthy persistence technique — allows token issuance without a visible secret) `[T1098.001 – Account Manipulation: Additional Cloud Credentials]`

**Lateral movement / resource access**
- Role assignment granting access to subscriptions/resource groups the identity hasn't touched before `[T1078.004 – Valid Accounts: Cloud Accounts]`
- Anomalous access to Key Vault (secret/certificate retrieval) outside normal application behavior `[T1555.006 – Credentials from Password Stores: Cloud Secrets Management]`
- Anomalous storage account access — especially access to storage accounts not associated with the user's normal role `[T1530 – Data from Cloud Storage]`
- Use of a managed identity's token from an unexpected source `[T1550.001 – Use Alternate Authentication Material: Application Access Token]`
- Access to admin portals (Azure Portal, Entra admin center) from an account that normally only authenticates via application/API `[T1078.004 – Valid Accounts: Cloud Accounts]`

**Exfiltration / objective**
- Bulk download from SharePoint/OneDrive or mailbox export/forwarding rule creation `[T1114.003 – Email Collection: Email Forwarding Rule]`
- Mailbox rule creation that auto-forwards or deletes mail (classic post-compromise persistence/exfil pattern) `[T1114.003 – Email Collection: Email Forwarding Rule]`
- Data movement to storage accounts or endpoints outside the tenant's normal egress pattern `[T1567.002 – Exfiltration Over Web Service: Exfiltration to Cloud Storage]`
- New external guest user invitations, or new sharing links with broad access `[T1136.003 – Create Account: Cloud Account]`

---


## 2.4 Log Sources to Check

| Log source | Where | Retention to confirm |
|---|---|---|
| Entra ID Sign-in logs | Entra admin center / exported to Sentinel or a Log Analytics workspace | Native retention is short (commonly 30 days) — confirm export/retention pipeline exists *before* it's needed |
| Entra ID Audit logs | Entra admin center / Log Analytics | Same retention caveat as above |
| Entra ID Protection risk detections | Entra admin center | Retention tied to license tier — confirm |
| Azure Activity Log | Azure Portal / Log Analytics | 90 days native; export for longer |
| Microsoft 365 Unified Audit Log | Microsoft Purview compliance portal | Varies by license (90 days to 1 year+) |
| Resource-level diagnostic logs (Key Vault, Storage) | Log Analytics workspace (must be configured per-resource) | Confirm diagnostic settings are actually enabled on sensitive resources — this is a common gap found *during* an incident, too late to help |

**Preparation dependency:** this section assumes logs are actually being
exported to a long-retention workspace and diagnostic settings are enabled
on sensitive resources. If that isn't true yet, it's a Section 1
(Preparation) gap to close before this playbook is fully operational — flag
it as a prerequisite, not an assumption.

---

## 2.5 Criteria for Confirming a "Real" Incident vs. False Positive

An event graduates from "alert" to "incident" when **any** of the following are true:

- A privileged role assignment, new credential, or new federated identity credential appears on an account/app that the owning team did not request and cannot immediately explain
- Sign-in activity is confirmed inconsistent with the user's account (verified directly with the user — not assumed)
- Any activity touches a Tier-0 asset (Global Admin-capable accounts, Key Vaults holding production secrets, the Entra ID tenant configuration itself) regardless of confidence level in the original signal
- Multiple independent low-confidence signals correlate to the same identity within a short window (e.g. atypical travel + legacy auth attempt + new device, same account, same hour)

Conversely, treat as false positive (but log the determination and reasoning) when:

- The user confirms the activity directly (e.g. "yes, I was traveling and signed in from a hotel")
- The signal is explained by a known, approved change (e.g. a new service principal was in fact created by an engineer per an approved change ticket)
- A single low-confidence heuristic fires with no corroborating signal and no privileged scope involved

**Important:** "false positive" determinations should still be logged with
the reasoning. A pattern of dismissed low-confidence alerts on the same
identity is itself a signal worth escalating even if each individual alert
was reasonably dismissed.

---

## 2.6 Initial Severity Assignment Criteria

Maps to the SEV1–SEV4 scale defined in Section 1.6. At detection time,
assign based on the following decision order (stop at the first match):

1. **Confirmed activity involving a Global Administrator, Privileged Role Administrator, or any role capable of granting further privilege** → **SEV1**, regardless of how the activity was first detected
2. **Confirmed unauthorized role assignment, new app registration with high-risk permissions, or new federated identity credential, on any account** → **SEV1**
3. **Confirmed compromised standard-privilege account with evidence of follow-on activity** (access beyond normal pattern, new device persisted) → **SEV2**
4. **High-confidence risk signal (e.g. verified leaked credential, token replay detection) with no confirmed follow-on activity yet** → **SEV2**, pending investigation
5. **Heuristic/probabilistic signal only (atypical travel, unfamiliar properties), no privileged scope, no corroborating signal** → **SEV3**
6. **Informational finding, policy violation, no compromise indication** → **SEV4**

This severity is provisional and set by whoever triages the alert — it is
not a committee decision at this stage. The IC can and should re-assess
once assigned; the goal of this table is speed at the moment of first
contact, not precision.

---

## 2.7 Consulting Counsel — Reasonableness Check

*The Legal/Privacy Liaison role (Section 1.2) reviewed this section against
the escalation and confirmation criteria above. Summary of that review:*

**Generally reasonable, with three flags:**

1. **The SEV1 trigger in 2.6, item 2, is broad by design — and that's defensible.** Automatically escalating *any* unauthorized role assignment or high-risk app registration to SEV1 will produce some false-alarm fire drills. But the asymmetry favors over-triggering here: the cost of a false SEV1 is a wasted hour of a few people's time; the cost of under-triggering on a genuine privilege-escalation persistence mechanism is a re-compromise after you think you've recovered. Legal counsel review would generally support keeping this aggressive rather than tuning it down for alert fatigue — tune it down later with data, not up front on assumption.

2. **2.5's "false positive" logging requirement is doing real legal work, not just hygiene.** If this incident ever becomes a regulatory matter or litigation, a documented, contemporaneous record showing the organization *evaluated* a signal and had a reasoned basis for dismissing it is materially different from silence. An investigator or plaintiff's counsel reconstructing the timeline later will treat "we saw it and made a documented call" very differently from "we saw it and there's no record of why we didn't act." This is worth keeping even though it adds friction — don't cut it for speed.

3. **One gap worth adding before this section is final:** there's no explicit trigger here for *when Legal gets looped in during Detection & Analysis* — Section 1.3 has a general "data exposure plausible → Legal within 30 min" rule, but that's pegged to data exposure, not to privileged identity compromise itself. In a Global Admin compromise scenario, Legal/Privacy arguably should be notified at SEV1 assignment (2.6, items 1–2) even before data exposure is confirmed, since the *scope of what the attacker could plausibly touch* is now tenant-wide. Recommend adding an explicit line to 2.6: "SEV1 assignment via items 1 or 2 triggers the Section 1.3 Legal escalation path immediately, not contingent on confirmed data access."

**On retention (2.4):** the note about 30-day native Entra ID log retention
is worth flagging to counsel independently of this playbook — if the
organization has *any* regulatory retention obligation (e.g. under
contractual, SOC 2, or breach-notification-law recordkeeping expectations),
30 days is almost certainly too short to rely on natively, and this
playbook is correct to flag the export pipeline as a hard prerequisite
rather than a nice-to-have.

---

## Open items for Section 3 (Containment)
- [ ] Build the containment decision tree flagged in Section 1's open items — disable user vs. revoke sessions/tokens vs. block sign-in vs. broader tenant action, mapped to the severity/IOC categories established here
- [ ] Incorporate the Legal escalation timing fix from 2.7 item 3 into Section 1.3 as a cross-reference
- [ ] Decide whether service-principal/app-registration containment (disabling vs. deleting credentials vs. revoking consent) gets its own subsection given how different it is from user-account containment
