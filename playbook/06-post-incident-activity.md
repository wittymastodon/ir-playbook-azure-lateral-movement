# Incident Response Playbook — Section 6: Post-Incident Activity

> **Scenario:** applies generally, not scenario-specific — this section
> describes the *process* that governs how a closed incident gets turned
> into documentation, metrics, and organizational improvement. The
> artifacts this process produces (finalized timeline, post-incident
> report, lessons-learned document) already exist as templates and are
> demonstrated filled-in for Case STRA-2026-0801-01 — this section is about
> *when* and *by whom* those get produced, not what goes in them.

---

## 6.1 Timeline Finalization

The working timeline (`incident-timeline-template.md`, owned by the
Scribe throughout the incident per Section 1.2) gets converted into the
presentation-ready version (`incident-timeline-final.md`) once the case
is substantially closed — specifically, once Section 4.7's monitoring
window has completed with no recurrence, not before. Finalizing a
timeline before the monitoring window closes risks having to revise a
document that's already been distributed.

**Owner:** Scribe, reviewed by Incident Commander before distribution.
**Timing:** within 3 business days of monitoring-window closure.

---

## 6.2 Root Cause Analysis (RCA)

Root cause is proposed during Eradication (Section 4.1) but isn't
finalized until Post-Incident — investigation sometimes reveals
additional contributing factors after the acute response ends and
people have time to think rather than react. **Root cause is not always
single-factor** — Case STRA-2026-0801-01 is a useful worked example of
this: the phishing/token-theft vector and the over-provisioned storage
permission were both necessary conditions, and neither alone would have
produced the same outcome. RCA should resist the pressure to name one
tidy cause when the evidence supports several compounding ones.

**Owner:** Technical Lead drafts, Incident Commander and Legal/Privacy
Liaison review, before the post-incident report's Root Cause section
(Section 2 of that document) is finalized.

**Principle carried from Section 2.7 forward:** RCA findings that touch
on legal or regulatory exposure get the same Legal-review treatment
before finalization that the insurance/legal package's own Root Cause
field already requires — these two documents should never state root
cause differently from each other.

---

## 6.3 Metrics

Every closed incident produces, at minimum, the four metrics already
defined in the post-incident report template: **MTTD, MTTC, MTTR, and
total case duration.** These are pulled from the finalized timeline's
dwell-time summary — never recalculated independently, per the
consistency principle established when the post-incident report
template was built.

**Recommended addition beyond the single-case view:** maintain a
running metrics log across incidents (a simple spreadsheet or table is
sufficient — no new tooling required) so MTTD/MTTC/MTTR can be tracked
as a trend over time, not just reported per-case. A single incident's
17.5-hour MTTD means little in isolation; whether that number is
improving or worsening across a year of incidents is what actually
tells you whether the on-call routing fix (Lessons Learned standing #6)
worked. **This log doesn't exist yet in this repo — flagged as an open
item below**, not built here, since it's a lightweight tracking artifact
better scoped on its own rather than folded into this section.

**Owner:** Incident Commander reports metrics at the lessons-learned
meeting (6.4); Communications Lead or a designated metrics owner
maintains the running log.

---

## 6.4 Lessons Learned Meeting

**Timing:** within 5–10 business days of case closure — soon enough
that details are fresh, far enough out that people aren't still in
acute-response mode and can think clearly about process rather than
just relief that the incident is over.

**Attendees:** all Section 1.2 roles who were active in the response,
plus the Executive Sponsor for sign-off on any recommendation requiring
resource commitment or policy change (see Case STRA-2026-0801-01's
standing recommendation #7 for a concrete example of exactly this kind
of decision).

**Ground rule — blameless by design, not just by aspiration:** this
meeting examines what happened and why the process did or didn't catch
it, not who should have caught it faster. A meeting that produces "Jordan
should have checked the dashboard sooner" instead of "our dashboard
review cadence has a structural 17-hour gap" has failed at its actual
purpose, regardless of how the individual conversation felt in the room.
The case-file lessons-learned document's own What Worked/What Didn't
table is written in this spirit — process-focused, not person-focused —
and the meeting should be run the same way.

**Output:** the per-incident recommendations get logged in a case-specific
lessons-learned document (see `case-lessons-learned-STRA-2026-0801-01.md`
for the worked example). Recommendations that are general-purpose fixes
rather than one-off items get promoted into the standing recommendations
section of the master `lessons-learned-smart-goals.md` document — this
distinction matters and should be made explicitly in the meeting, not
decided unilaterally afterward by whoever writes up the notes.

---

## 6.5 Recommendation Tracking to Closure

A recommendation that's written down and never implemented is worse
than not having found the gap at all — it creates a paper trail showing
the organization knew about a risk and didn't act, which is a genuinely
bad position to be in if a similar incident happens again.

Every approved recommendation gets:
- An owner (a named person, not a team)
- A due date
- A tracked status, reviewed at a recurring cadence (recommend monthly, tied to a standing security review meeting rather than an ad hoc check-in)

**Escalation:** a recommendation more than one full review cycle overdue
gets escalated to the Executive Sponsor directly — this is the same
principle already applied to deferred recommendations like Case
STRA-2026-0801-01's standing #7, just extended to cover silent overrun as
well as explicit deferral.

**Owner:** Incident Commander owns the tracking process; individual
recommendation owners own their specific items.

---

## 6.6 Playbook & Process Updates

Findings from an incident that reveal an actual gap in this playbook —
not just in the organization's tooling or access controls — get folded
back into the relevant section directly. This isn't hypothetical: this
project's own development did exactly this multiple times, and it's
worth naming as the intended pattern rather than something unusual:

- Section 2.3's Initial Access category was missing an IOC category for session-token theft until Case STRA-2026-0801-01 surfaced the gap and it was added directly to the section.
- Section 1.3's Legal escalation table was missing a trigger for privileged-identity compromise until Section 2.7's counsel review caught it.

**Process:** the Technical Lead proposes the specific section edit at
the lessons-learned meeting; the Incident Commander approves; the edit
is made promptly rather than queued indefinitely, since a playbook gap
identified but not fixed is exactly the "found it and didn't act" risk
described in 6.5.

**Open gap in this repo, worth naming rather than ignoring:** Sections
1–5 don't currently carry their own document-revision tracking (the
"Document Revision" field pattern used on every case-file artifact was
never retrofitted onto the playbook sections themselves). This is an
inconsistency — the playbook is exactly the kind of living document that
should show *when* it was last meaningfully changed and why. Flagged as
an open item for the repo-finalization pass rather than fixed here, to
keep this section about process rather than turning into a formatting
pass across five other files.

---

## 6.7 Case Closure

A case moves from "Monitoring" to formally "Closed" (per the worksheet's
Status field) only when **all** of the following are true:
- [ ] Section 4.7's tiered monitoring window has completed with no recurrence
- [ ] The finalized timeline (6.1) is complete and distributed
- [ ] RCA (6.2) is finalized and reflected identically in the post-incident report and any insurance/legal package
- [ ] Metrics (6.3) are recorded, both in the post-incident report and the running metrics log
- [ ] The lessons-learned meeting (6.4) has occurred and its output is logged
- [ ] Every recommendation from that meeting has an owner and due date (6.5) — not necessarily complete yet, but not un-tracked
- [ ] Any playbook edits identified (6.6) are made or explicitly scheduled

This checklist is itself a natural fit for the investigation worksheet —
worth adding as a final section on that PDF in a future revision, rather
than living only in this playbook text. Flagged as an open item, not
built here.

---

## Open items
- [ ] Build a lightweight cross-incident metrics log (6.3) — not yet a repo artifact
- [ ] Retrofit Document Revision tracking onto Sections 1–5 (6.6) — repo-finalization pass
- [ ] Add a Section 6 case-closure checklist to the investigation worksheet PDF (6.7)
- [ ] Confirm whether the case-closure checklist above should also live as its own standalone template, the way the timeline and lessons-learned documents do, or stay embedded in this section
