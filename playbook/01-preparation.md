# Incident Response Playbook — Section 1: Preparation

> **Scenario:** Unauthorized access / lateral movement in a Microsoft Azure
> environment, with Entra ID (formerly Azure AD) as the identity backbone —
> no on-prem Active Directory. This scenario centers on an attacker gaining
> an initial foothold (commonly via phished credentials or a compromised
> token) and then moving laterally through Azure RBAC roles, service
> principals, and connected resources rather than through classic
> Windows-domain lateral movement (PsExec, SMB, domain admin). This shapes
> the tooling, roles, and escalation detail throughout this section.

---

## 1.1 Scope

This playbook covers incident response for security incidents affecting:

- **In scope:** Entra ID (identity, authentication, conditional access,
  privileged roles), Azure production environment (subscriptions, resource
  groups, VMs, storage, Key Vault), Azure AD-connected SaaS applications
  (SSO-integrated apps), service principals and managed identities, and
  corporate endpoints (laptops/desktops) as the typical initial-access
  vector
- **Out of scope (handled by separate playbooks):** availability-only
  incidents with no security indicator (see Site Reliability incident
  process), physical security incidents, HR/personnel misconduct not
  involving systems, on-prem infrastructure (this org is Azure-native — no
  on-prem AD or hybrid identity sync in scope)

This playbook assumes a mid-size organization (roughly 200–2,000 employees)
with a small, centralized security team rather than a dedicated 24/7 SOC —
this shapes the on-call and escalation assumptions below. It also assumes
cloud-native identity: no on-prem domain controller to fall back on, which
means Entra ID itself is both the primary attack surface and, if compromised
at the Global Administrator level, a single point of catastrophic failure.

---

## 1.2 Roles & Responsibilities

| Role | Responsibility | Typical Owner |
|---|---|---|
| **Incident Commander (IC)** | Owns the overall response. Makes final containment/eradication calls, sets update cadence, decides when to escalate or stand down. Does *not* personally do hands-on technical work once IC — that's a conflict of focus. | Security team lead, or senior IR responder on-call |
| **Technical Lead** | Directs the technical investigation and containment/eradication actions. Coordinates the responders doing hands-on work. | Senior security engineer |
| **Communications Lead** | Owns all external and internal messaging — status updates, exec briefings, customer/legal/PR liaison. Filters technical detail into stakeholder-appropriate language. | Security manager, or delegated to IC if team is small |
| **Scribe** | Maintains the running incident timeline in real time (not reconstructed afterward). Every action, decision, and timestamp gets logged as it happens. | Any available responder, rotates if long-running |
| **Legal/Privacy Liaison** | Advises on breach notification obligations, evidence handling requirements, and law enforcement engagement. Brought in as soon as data exposure is plausible, not confirmed. | In-house counsel or outside breach counsel |
| **Executive Sponsor** | Single point of executive accountability; authorizes high-impact decisions (e.g. taking production systems offline, paying a ransom — see 1.3). | CTO/CISO or designated VP |

**Staffing note:** in a small-team org, one person often holds two roles
(e.g. Technical Lead + Scribe is a bad combination — scribe duties get
dropped under pressure; IC + Communications Lead is more survivable). The
playbook should name a primary and backup for each role, not just a title.

---

## 1.3 Contact List / Escalation Path

### Internal escalation
| Trigger | Escalate to | Within |
|---|---|---|
| Any confirmed SEV1/SEV2 incident (see 1.6) | Security team lead → IC assignment | 15 min |
| Data exposure plausible (PII, customer data, credentials) | Legal/Privacy Liaison | 30 min of confirmation |
| **Privileged identity compromise confirmed** (Global Administrator, Privileged Role Administrator, or any SEV1 assignment under Section 2.6 items 1–2) | Legal/Privacy Liaison | Immediate, at time of SEV1 assignment — **not contingent on confirmed data access.** Rationale: privileged-role compromise means tenant-wide blast radius must be assumed until scoped, which is itself a fact Legal needs before data exposure is even confirmed. *(Added per Section 2.7 counsel review — closes a gap where this table was previously scoped only to data exposure, not identity-level compromise.)* |
| Ransomware / extortion indicators | Executive Sponsor + Legal | Immediate |
| Suspected insider involvement | Legal + HR (bypass normal manager chain) | Immediate |
| Media inquiry received | Communications Lead + PR/Legal | Immediate, before any response sent |

### External escalation
| Contact | When | Notes |
|---|---|---|
| Outside breach counsel | Any incident with plausible regulatory exposure | Engage early — engagement itself can trigger privilege protections for the investigation |
| Cyber insurance carrier | Any incident that may become a claim | Many policies require notification within a specific window (check policy — commonly 24–72h) to preserve coverage |
| Law enforcement (FBI/local field office) | Ransomware, extortion, suspected nation-state activity | Decision made by IC + Legal + Executive Sponsor jointly, not unilaterally |
| Microsoft support (Azure/Microsoft 365 Sentinel/Defender support, or Microsoft's DART incident response team for severe cases) | Compromise confirmed within Entra ID or Azure infrastructure itself (not just customer-configured resources) | Have Azure support plan tier and emergency escalation path pre-identified, not looked up mid-incident. Note: Microsoft support can assist with tenant-level investigation but does not replace your own IR process. |

**Maintenance requirement:** this contact list is reviewed and re-verified
quarterly. A contact list with a stale phone number is worse than no list —
it creates false confidence during the exact moment speed matters most.

---

## 1.4 Tools and Access

| Category | Tool (example — replace with your actual stack) | Pre-incident requirement |
|---|---|---|
| SIEM | Centralized log aggregation and alerting | Responders have standing read access, not requested ad hoc |
| EDR | Endpoint detection & response agent on all managed endpoints | IC and Technical Lead have isolation/quarantine privileges pre-provisioned |
| Identity/IAM | Entra ID admin center (Microsoft Entra portal) | At least two break-glass Global Admin accounts exist, excluded from Conditional Access policies, credentials sealed (e.g. in a physical safe or offline vault) and access audited on every use |
| Cloud/Azure | Microsoft Defender for Cloud, Microsoft Sentinel (or equivalent SIEM), Azure Activity Log / Entra Sign-in & Audit Logs | Responders have standing Security Reader (minimum) access across subscriptions pre-provisioned; a dedicated IR/investigation subscription or resource group identified in advance |
| Forensic imaging | Disk/memory imaging toolkit; Azure VM snapshot capability | Process for taking a forensic snapshot of a compromised Azure VM (disk snapshot to isolated resource group) documented and tested before it's needed |
| Network | Network Security Groups (NSGs) / Azure Firewall management | Ability to isolate a VM or subnet via NSG rule change without a change-ticket approval delay |
| Secure comms | Out-of-band channel (see 1.5) | Provisioned and tested before it's needed |
| Documentation | Shared incident workspace (timeline doc, evidence log) | Templates pre-built (see Supporting Artifacts), not created from scratch mid-incident |

**Jump kit check:** physical/digital jump kit contents are inventoried
monthly. An IR jump kit nobody has opened since it was assembled is a jump
kit you don't actually have.

---

## 1.5 Communication Channels

- **Primary channel:** dedicated incident chat channel (e.g. Slack/Teams),
  created fresh per incident from a template, named with incident ID
- **Out-of-band channel:** a channel that does *not* depend on Entra ID
  authentication — e.g. a separate messaging app on personal devices tied to
  personal accounts, or a phone bridge. This is critical in this scenario:
  if the attacker has compromised Entra ID at a privileged level, they may
  have access to Exchange Online, Teams, and SharePoint (anything
  SSO-gated through the identity provider that was just compromised). A
  primary channel that itself depends on Entra ID is a single point of
  failure the attacker may already control.
- **Status update cadence:** every 30 minutes during active SEV1, every 2
  hours during SEV2, daily during extended eradication/recovery
- **Stakeholder briefing:** separate from the technical incident channel —
  executives get the Communications Lead's translated summary, not a firehose
  of the technical channel

---

## 1.6 Severity / Priority Classification

| Severity | Definition | Examples | Response |
|---|---|---|---|
| **SEV1 — Critical** | Active compromise with ongoing impact: confirmed unauthorized access to a privileged Entra ID role, active lateral movement across subscriptions/resources, or confirmed data exfiltration from production data stores | Confirmed compromise of a Global Administrator or Privileged Role Administrator account; attacker observed creating new service principals or app registrations for persistence; anomalous mass data access from Key Vault or storage accounts | Immediate, all responder roles activated, IC assigned within 15 min |
| **SEV2 — High** | Confirmed compromise, contained or limited in scope, but with potential to escalate | Single user account compromised with confirmed malicious sign-in (impossible travel, new device + MFA bypass); suspicious Azure RBAC role assignment attempt blocked | IC assigned within 30 min, full team engaged same business day |
| **SEV3 — Moderate** | Suspicious activity requiring investigation, not yet confirmed malicious, or confirmed but low-impact | Phishing email reported and clicked, no evidence of follow-on sign-in activity; isolated risky sign-in flagged by Entra ID Protection and auto-remediated | Investigated within 4 business hours |
| **SEV4 — Low** | Policy violation or low-risk finding with no indication of compromise | Vulnerability scan finding, expired cert, informational alert | Handled within normal ticket queue |

**Assignment principle:** severity is assigned based on worst *plausible*
scope at time of triage, not confirmed scope — you downgrade as
investigation narrows things down, not the reverse. This is why any
confirmed compromise of a privileged Entra ID role starts at SEV1 even
before the full extent of lateral movement is known — in a cloud-native
identity model, a privileged role compromise *is* the equivalent of domain
admin compromise, and the blast radius (every connected subscription and
SSO'd app) needs to be assumed wide until proven otherwise.

---

## Open items for next sections
- [ ] Name placeholder personas for each role in 1.2 (for tabletop realism) — e.g. tie to fictional employee names used in the incident timeline
- [ ] Section 2 (Detection & Analysis) should specify exact Entra ID / Defender / Sentinel log sources and signal names (sign-in logs, audit logs, risky sign-ins, UAL) — not generic "SIEM alert"
- [ ] Section 3 (Containment) needs an explicit decision tree for Entra ID-specific short-term actions: disable user vs. revoke sessions/tokens vs. block sign-in vs. suspend the whole tenant's external sharing — these have very different blast radii and reversibility
- [ ] Confirm the out-of-band comms plan (1.5) as a deliberate tabletop inject — testing whether participants actually switch to it when told Entra ID may be compromised
