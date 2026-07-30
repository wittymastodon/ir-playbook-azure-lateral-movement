# Incident Response Playbook — Incident Timeline Template

> **Purpose:** a single running record of everything that happened during
> an incident — both what the attacker did and what the response team did
> — built in real time, not reconstructed afterward. This directly
> supports three things downstream: Section 6's post-incident metrics
> (time-to-detect, time-to-contain, time-to-recover), the investigation
> worksheet's evidence log, and any legal/regulatory review that ever asks
> "walk me through exactly what happened and when."
>
> **This is a plug-and-play framework** — copy the table structure below
> per incident, don't edit this file directly. For a fully worked example,
> see `scenario-timeline-STRA-2026-0801-01.md`.

---

## How to use this template

1. **Owned by the Scribe** (Section 1.2) — logged live during the incident, not filled in after the fact from memory. A timeline reconstructed after the fact is a weaker document and reads as one to anyone reviewing it later.
2. **Every timestamp in UTC.** Responders and systems span time zones; standardizing on UTC avoids an entire category of reconciliation error. If a source log is in local time, convert it and note the original in the Notes column rather than silently dropping the discrepancy.
3. **One row per discrete event or action** — don't batch multiple actions into one row even if they happened close together. Granularity here is what makes the later metrics calculation (Section 6) actually accurate rather than estimated.
4. **Tag every row's Actor as either Attacker or Responder** (or System, for automated tooling). This distinction is what lets you later calculate:
   - **Time to Detect (MTTD):** earliest confirmed *Attacker* row → first *Responder* row marking detection/confirmation
   - **Time to Contain (MTTC):** detection confirmation → first *Responder* row marking a completed containment action
   - **Time to Recover (MTTR):** containment → first *Responder* row marking return-to-production per Section 5.1
5. **Cite the evidence source for every row using its Evidence ID (`EVD-###`)** — assigned once at collection per Section 3.2.3's convention, referenced identically here and in the post-incident report/insurance package. Don't re-describe the same item differently across documents — the ID is the shared key.
6. **Attacker-side rows are inferred from evidence, not assumed** — if timing is uncertain (e.g. "sometime between log gap X and Y"), say so explicitly in Notes rather than picking a single timestamp that implies more precision than the evidence supports.
7. **An automated alert firing (System) is not the same as detection being confirmed (Responder).** Don't collapse these into one row — the gap between them is real, often meaningful (see the worked example for why), and it's exactly what MTTD is supposed to measure honestly.

---

## Timeline Table

| # | Timestamp (UTC) | Phase | Actor | Event / Action | ATT&CK ID (if applicable) | Evidence ID (EVD-###) | Logged By | Notes |
|---|---|---|---|---|---|---|---|---|
| 1 | YYYY-MM-DD HH:MM | Initial Access | Attacker | *(e.g. Phished credential used for first sign-in)* | T1078.004 | *(EVD-###)* | | |
| 2 | YYYY-MM-DD HH:MM | Detection | System | *(e.g. Automated alert fired)* | — | *(EVD-###)* | | |
| 3 | YYYY-MM-DD HH:MM | Detection | Responder | *(e.g. Alert reviewed, detection confirmed, severity assigned per Section 2.6)* | — | *(EVD-###)* | | |
| 4 | YYYY-MM-DD HH:MM | Containment | Responder | *(e.g. Sessions revoked per Section 3.3 Path B)* | — | *(EVD-###)* | | |
| 5 | YYYY-MM-DD HH:MM | Containment | Responder | *(e.g. Forensic image captured per Section 3.2)* | — | *(EVD-### + hash)* | | |
| 6 | YYYY-MM-DD HH:MM | Eradication | Responder | *(e.g. Malicious app registration removed per Section 4.2)* | — | *(EVD-###)* | | |
| 7 | YYYY-MM-DD HH:MM | Recovery | Responder | *(e.g. System returned to production per Section 5.1)* | — | *(EVD-###)* | | |
| … | | | | | | | | |

*(Rows above are structural examples only — replace with actual incident
data. Add rows as needed; don't compress the table to fit a fixed length.)*

---

## Supplementary sections (fill in once the table above is substantially complete)

### Dwell time summary
- Earliest confirmed attacker activity: `[timestamp]`
- Detection/confirmation: `[timestamp]` → **Dwell time (MTTD): `[calculated]`**
- Containment complete: `[timestamp]` → **Time to Contain (MTTC): `[calculated]`**
- Recovery/return to production: `[timestamp]` → **Time to Recover (MTTR): `[calculated]`**

### Known gaps in the timeline
Document any period where evidence doesn't clearly establish what
happened — this is more credible than a timeline that implies complete
knowledge it doesn't have. Reference the Section 2.4 log retention caveat
if a gap is retention-related rather than investigation-related.

### Cross-references
- Investigation worksheet case number: `[ ]`
- Related Section 3.7.1 IOC pivot findings (if scope expanded beyond initial timeline): `[ ]`
- Post-incident report reference (once Section 6 is complete): `[ ]`
