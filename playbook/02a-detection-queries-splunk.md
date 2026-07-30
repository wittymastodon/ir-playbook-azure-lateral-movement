# Incident Response Playbook — Detection Queries: Splunk (Entra ID / Azure)

> **Scope note:** This appendix supports Section 2 (Detection & Analysis).
> Environment is fully remote/cloud-only — no on-prem network, so detection
> is entirely identity- and cloud-control-plane-based. Splunk is the SIEM
> of record in this environment, ingesting Entra ID sign-in/audit logs and
> Microsoft 365 Unified Audit Log data via the **Splunk Add-on for
> Microsoft Cloud Services** (or equivalent). Field names below assume that
> add-on's default sourcetypes — adjust to your actual add-on/version, as
> field naming has changed across releases.
>
> Assumed sourcetypes: `aad:signin` (Entra ID sign-in logs), `aad:audit`
> (Entra ID audit logs), `o365:management:activity` (Unified Audit Log),
> `azure:keyvault` / `azure:storage` (resource diagnostic logs).
>
> Every query below is a **starting point for tuning**, not a
> production-ready detection — thresholds, allowlists (known travel,
> approved service accounts, expected admin activity) need to be built in
> against your actual environment baseline before these go live.
>
> Each query is tagged with its closest MITRE ATT&CK (Enterprise)
> technique ID, matching the mapping used in Section 2.3 — spot-check
> against attack.mitre.org before publishing, as sub-technique IDs are
> revised periodically.

---

## 1. Initial Access / Credential Compromise (maps to Section 2.3.1)

**Impossible travel — same user, two geographies, implausible transit time**
`[T1078.004 – Valid Accounts: Cloud Accounts]`
```spl
index=aad sourcetype="aad:signin" resultStatus=Success
| iplocation ipAddress
| eval city=coalesce(City,"unknown")
| sort 0 user _time
| streamstats current=f last(_time) as prev_time, last(city) as prev_city, last(ipAddress) as prev_ip by user
| eval mins_between=round((_time-prev_time)/60,1)
| where isnotnull(prev_city) AND city!=prev_city AND mins_between<180
| table _time user city prev_city ipAddress prev_ip mins_between
```

**Legacy authentication protocol use (bypasses Conditional Access/MFA)**
`[T1556.006 – Modify Authentication Process: Multi-Factor Authentication]`
```spl
index=aad sourcetype="aad:signin" resultStatus=Success
  clientAppUsed IN ("Other clients", "IMAP", "IMAP4", "POP3", "SMTP", "Exchange ActiveSync")
| table _time user ipAddress clientAppUsed appDisplayName conditionalAccessStatus
```
*Note: if legacy auth is supposed to be fully blocked tenant-wide, any hit
here is worth treating as high-signal, not just a tuning candidate.*

**Successful sign-in immediately following a burst of failures (password spray success)**
`[T1110.003 – Brute Force: Password Spraying]`
```spl
index=aad sourcetype="aad:signin" ipAddress=*
| transaction user maxpause=10m
| eval fail_count=mvcount(mvfilter(match(resultStatus,"Failure")))
| where fail_count>=5 AND match(resultStatus,"Success$")
| table _time user ipAddress fail_count duration
```

---

## 2. Privilege Escalation / Persistence (maps to Section 2.3.2)

**New role assignment to a privileged role**
`[T1098.003 – Account Manipulation: Additional Cloud Roles]`
```spl
index=aad sourcetype="aad:audit" category="RoleManagement"
  operationName="Add member to role"
| eval role=mvindex('targetResources{}.modifiedProperties{}.newValue', 0)
| search role IN ("*Global Administrator*", "*Privileged Role Administrator*", "*Application Administrator*")
| table _time initiatedBy.user.userPrincipalName targetResources{}.userPrincipalName role
```

**New app registration or service principal granted high-risk permission**
`[T1136.003 – Create Account: Cloud Account]`
```spl
index=aad sourcetype="aad:audit"
  operationName IN ("Add app role assignment to service principal", "Consent to application")
| eval permission=mvindex('targetResources{}.modifiedProperties{}.newValue', 0)
| search permission IN ("Directory.ReadWrite.All", "Mail.Read", "Mail.ReadWrite", "Mail.Send", "Files.ReadWrite.All")
| table _time initiatedBy.user.userPrincipalName targetResources{}.displayName permission
```

**New credential or federated identity credential added to an application**
`[T1098.001 – Account Manipulation: Additional Cloud Credentials]`
```spl
index=aad sourcetype="aad:audit"
  operationName="Update application"
| search 'targetResources{}.modifiedProperties{}.displayName' IN ("KeyDescription", "FederatedIdentityCredentials")
| table _time initiatedBy.user.userPrincipalName targetResources{}.displayName 'targetResources{}.modifiedProperties{}.newValue'
```
*This is one of the higher-value queries in this list — a new federated
identity credential lets an attacker mint tokens without a visible client
secret, and it's easy to miss in manual log review. Worth alerting on
in near-real-time rather than batch review.*

**Conditional Access policy modified or disabled**
`[T1556.009 – Modify Authentication Process: Conditional Access Policies]`
```spl
index=aad sourcetype="aad:audit" category="Policy"
  operationName IN ("Update policy", "Delete policy")
| search 'targetResources{}.displayName'="*Conditional Access*" OR category="ConditionalAccess"
| table _time initiatedBy.user.userPrincipalName operationName targetResources{}.displayName
```

---

## 3. Lateral Movement / Resource Access (maps to Section 2.3.3)

**Role assignment granting access to a new subscription/resource group**
`[T1078.004 – Valid Accounts: Cloud Accounts]`
```spl
index=azure sourcetype="azure:audit" operationName="Microsoft.Authorization/roleAssignments/write"
| stats earliest(_time) as first_seen by caller, roleDefinitionId, scope
| where first_seen > relative_time(now(), "-7d")
```
*Baseline note: this only surfaces something useful once you've established
a "known assignment history" — first run will be noisy. Recommend seeding
an allowlist of expected recent change-managed assignments before treating
this as an alerting query.*

**Anomalous Key Vault secret/certificate access**
`[T1555.006 – Credentials from Password Stores: Cloud Secrets Management]`
```spl
index=azure sourcetype="azure:keyvault" OperationName IN ("SecretGet", "CertificateGet", "KeyGet")
| stats count by identity, vaultName, callerIpAddress
| where count > 0
| join identity type=left [ search index=aad sourcetype="aad:signin" | stats values(ipAddress) as known_ips by user | rename user as identity ]
| where NOT callerIpAddress IN (known_ips)
```

**Access to admin portals from an identity that normally only authenticates via API**
`[T1078.004 – Valid Accounts: Cloud Accounts]`
```spl
index=aad sourcetype="aad:signin" appDisplayName IN ("Azure Portal", "Microsoft Entra admin center")
| stats count by user
| join user type=left [ search index=aad sourcetype="aad:signin" earliest=-90d latest=-1d
    | stats count as historical_portal_logins by user, appDisplayName
    | where appDisplayName IN ("Azure Portal", "Microsoft Entra admin center") ]
| where isnull(historical_portal_logins)
```

---

## 4. Exfiltration / Objective (maps to Section 2.3.4)

**Mailbox auto-forwarding rule created**
`[T1114.003 – Email Collection: Email Forwarding Rule]`
```spl
index=o365 sourcetype="o365:management:activity" Operation="New-InboxRule"
| eval fwd=mvindex('Parameters{}.Value', 0)
| search 'Parameters{}.Name'="ForwardTo" OR 'Parameters{}.Name'="ForwardingSmtpAddress"
| table _time UserId Operation fwd
```

**Bulk download / mass file access from SharePoint or OneDrive**
`[T1530 – Data from Cloud Storage]`
```spl
index=o365 sourcetype="o365:management:activity" Operation IN ("FileDownloaded", "FileAccessed")
| bucket _time span=1h
| stats dc(SourceFileName) as unique_files count by UserId, _time
| where unique_files > 50
```

**New external guest invitation or broad sharing link created**
`[T1136.003 – Create Account: Cloud Account]`
```spl
index=o365 sourcetype="o365:management:activity"
  Operation IN ("Add user", "SharingSet", "AnonymousLinkCreated")
| search Workload="AzureActiveDirectory" OR Workload="SharePoint"
| table _time UserId Operation ObjectId
```

---

## 5. Statistical User Login Baselining

> These differ from Sections 1–4's rule-based queries above — instead of a
> fixed pattern match, they build a per-user historical baseline and alert
> on statistical deviation. This catches things fixed rules miss (e.g. a
> "normal-looking" location that's still new for *this specific user*).

**Build/refresh the per-user location baseline (scheduled daily, feeds a lookup)**
```spl
index=aad sourcetype="aad:signin" resultStatus=Success earliest=-30d@d latest=@d
| iplocation ipAddress
| stats count by user, City, Country
| eventstats sum(count) as total_by_user by user
| eval pct_of_logins=round(count/total_by_user*100,1)
| where pct_of_logins>=5
| table user City Country pct_of_logins
| outputlookup user_login_baseline.csv
```
*Run this as a scheduled search (daily) writing to a lookup table. The 5%
threshold excludes one-off travel from being "baselined in" — tune per
your actual user travel patterns.*

**Alert: sign-in from a location not in the user's baseline**
`[T1078.004 – Valid Accounts: Cloud Accounts]`
```spl
index=aad sourcetype="aad:signin" resultStatus=Success earliest=-15m
| iplocation ipAddress
| lookup user_login_baseline.csv user City Country OUTPUT pct_of_logins
| where isnull(pct_of_logins)
| table _time user City Country ipAddress
```

**Alert: sign-in volume anomaly (z-score style, catches scripted/automated access or token-replay abuse)**
`[T1550.001 – Use Alternate Authentication Material: Application Access Token]` (automated/scripted reuse pattern)
```spl
index=aad sourcetype="aad:signin" resultStatus=Success
| bucket _time span=1h
| stats count as hourly_count by user, _time
| eventstats avg(hourly_count) as avg_count, stdev(hourly_count) as stdev_count by user
| where avg_count>0 AND hourly_count > (avg_count + 3*stdev_count)
| table _time user hourly_count avg_count stdev_count
```
*A user who normally signs in 2–3 times/hour suddenly hitting 40 sign-ins/hour
is a stronger signal than any single "new location" hit — this catches
automated abuse (e.g. a script re-using a stolen token) that a human
attacker manually logging in would not produce.*

**Alert: first-time device or user-agent for a given user**
`[T1550.001 – Use Alternate Authentication Material: Application Access Token]`
```spl
index=aad sourcetype="aad:signin" resultStatus=Success earliest=-15m
| eval device_key=deviceDetail.deviceId
| lookup user_device_baseline.csv user device_key OUTPUT seen_before
| where isnull(seen_before)
| table _time user device_key ipAddress appDisplayName
```
*(Requires a companion baseline lookup built the same way as the location
one above, keyed on user + device ID instead of user + city.)*

---

## 6. Email Server / SMTP Monitoring

> **Assumption flagged:** environment is Exchange Online (cloud mail),
> ingested via message trace / mail flow logs — sourcetype assumed as
> `o365:exchange:messagetrace` for send/receive activity. If a separate
> mail security gateway is in place (e.g. Proofpoint, Mimecast), field
> names will differ — adjust accordingly. This section is written
> generically enough to adapt either way; the detection logic is what
> matters, not the exact sourcetype.

**Alert: outbound mail volume anomaly per mailbox (compromised account sending spam/phishing)**
`[T1534 – Internal Spearphishing]`
```spl
index=o365 sourcetype="o365:exchange:messagetrace" Direction="Outbound"
| bucket _time span=1h
| stats count as hourly_sent by SenderAddress, _time
| eventstats avg(hourly_sent) as avg_sent, stdev(hourly_sent) as stdev_sent by SenderAddress
| where avg_sent>0 AND hourly_sent > (avg_sent + 3*stdev_sent)
| table _time SenderAddress hourly_sent avg_sent stdev_sent
```

**Alert: spike in non-delivery reports / bounces for a single sender (mass-send signal)**
`[T1534 – Internal Spearphishing]` (secondary signal)
```spl
index=o365 sourcetype="o365:exchange:messagetrace" MessageTraceStatus="Failed"
| bucket _time span=1h
| stats count as ndr_count by SenderAddress, _time
| eventstats avg(ndr_count) as avg_ndr, stdev(ndr_count) as stdev_ndr by SenderAddress
| where avg_ndr>=0 AND ndr_count > (avg_ndr + 3*stdev_ndr) AND ndr_count>5
| table _time SenderAddress ndr_count
```
*A sudden bounce spike from one mailbox usually means it's blasting a
purchased/scraped list — a strong secondary signal even before any
recipient complains.*

**Alert: SMTP AUTH (legacy client submission) usage — direct mail-protocol view**
`[T1556.006 – Modify Authentication Process: Multi-Factor Authentication]`
```spl
index=aad sourcetype="aad:signin" clientAppUsed="SMTP" resultStatus=Success
| table _time user ipAddress appDisplayName
```
*This overlaps with Section 2's legacy-auth query by design — surfacing it
again here, filtered specifically to SMTP, makes it visible to whoever's
watching the mail-flow dashboard even if they're not also watching sign-in
logs.*

**Alert: SMTP connections spanning implausibly many source countries for one sending domain (relay abuse / compromised relay)**
`[T1567.002 – Exfiltration Over Web Service: Exfiltration to Cloud Storage]` (best-fit — verify against current matrix)
```spl
index=email sourcetype="smtp:connection"
| iplocation src_ip
| bucket _time span=1h
| stats dc(Country) as country_count values(Country) as countries by sender_domain, _time
| where country_count>3
| table _time sender_domain country_count countries
```

**Correlation: mailbox rule (forwarding) created, followed shortly by an outbound send spike from the same mailbox**
`[T1114.003 – Email Collection: Email Forwarding Rule]` + `[T1534 – Internal Spearphishing]`
```spl
index=o365 sourcetype="o365:management:activity" Operation="New-InboxRule"
| eval fwd=mvindex('Parameters{}.Value', 0)
| search 'Parameters{}.Name'="ForwardTo" OR 'Parameters{}.Name'="ForwardingSmtpAddress"
| rename UserId as SenderAddress
| join SenderAddress [ search index=o365 sourcetype="o365:exchange:messagetrace" Direction="Outbound" earliest=-1h
    | stats count as sent_count by SenderAddress ]
| where sent_count>10
| table _time SenderAddress fwd sent_count
```
*This chains two of the individually-noisier signals (rule creation,
volume spike) into one higher-confidence alert — either alone has real
false-positive potential; together, in a short window, they're a strong
account-takeover indicator.*

---



- **Baseline first, alert second.** Several queries above (role assignment
  history, admin portal access) are only meaningful once you know what
  "normal" looks like for this tenant — run them in report mode for 1–2
  weeks before wiring them to real-time alerting.
- **Legacy auth and federated identity credential queries are the
  exceptions** — these should alert immediately since legitimate use is
  rare-to-none in a modern, fully cloud-native tenant with legacy auth
  blocked by policy.
- **Correlate before escalating.** A single hit on an impossible-travel or
  admin-portal query is a Section 2.2 triage trigger, not an automatic
  SEV1 — cross-reference against Section 2.6's decision order using the
  account's actual privilege level.

## 7. Tuning & False-Positive Notes

- **Baseline first, alert second.** Several queries above (role assignment
  history, admin portal access, and all of Section 5's statistical
  baselines) are only meaningful once you know what "normal" looks like
  for this tenant — run them in report mode for 1–2 weeks before wiring
  them to real-time alerting. A stdev-based query built on 3 days of data
  is noise, not signal.
- **Legacy auth and federated identity credential queries are the
  exceptions** — these should alert immediately since legitimate use is
  rare-to-none in a modern, fully cloud-native tenant with legacy auth
  blocked by policy.
- **Correlate before escalating.** A single hit on an impossible-travel or
  admin-portal query is a Section 2.2 triage trigger, not an automatic
  SEV1 — cross-reference against Section 2.6's decision order using the
  account's actual privilege level.
- **Statistical thresholds (3×stdev) are a starting point, not gospel.**
  Low-volume users (e.g. an account that signs in twice a day) will trip
  a 3×stdev threshold on almost any variation — consider a minimum
  baseline volume floor before a user/mailbox is eligible for the
  statistical alerts in Sections 5–6, or they'll just generate noise.

## Open item
- [ ] Confirm actual field names against the specific Splunk add-on/version in use before treating these as copy-paste-ready — this appendix assumes the Microsoft Cloud Services add-on's default schema, which has shifted across versions.
