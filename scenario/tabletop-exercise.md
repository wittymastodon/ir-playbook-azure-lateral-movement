# Tabletop Exercise — "Locked Screen, Open Door"

> **Format: narrative-driven, discussion-based — not slide-phased.**
> The facilitator reads/paraphrases each inject aloud as the scenario
> unfolds in real time; participants respond as they actually would,
> not by selecting from pre-written options. This trades some
> repeatability for real engagement and genuine team buy-in — the room
> should feel like they're solving something, not watching a
> presentation.
>
> **Based on Case STRA-2026-0801-01** (`scenario-narrative.md`). Anyone
> who has read the case-file documents in this repo already knows the
> outcome — fine for demonstrating this format, but swap in a fresh
> scenario for a genuine repeat run with the same team.

---

## Exercise Overview

| Field | Value |
|---|---|
| Title | Locked Screen, Open Door |
| Duration | 90 minutes (75 min scenario + 15 min debrief) |
| Format | Facilitator-narrated, real-time discussion — no slides |
| Participants | Fill all Section 1.2 roles: Incident Commander, Technical Lead, Communications Lead, Scribe, Legal/Privacy Liaison, Executive Sponsor |
| Facilitator | Someone **not** playing a response role — runs injects, plays all NPCs (Dana, IT helpdesk, etc.), keeps time |
| Objective | Exercise Sections 2–5 of the playbook end-to-end under time pressure, in a scenario deliberately designed to look "explainable" before it isn't |

**Ground rules for the facilitator (read before running this):**
- Don't volunteer information participants don't ask for. If nobody asks "what does the sign-in log actually show," they don't get to see it yet — this is the whole point.
- Answer in-character as whatever system/person is being queried (see Facilitator Answer Key), not as "the narrator explaining the plot."
- If the group heads toward a *reasonable* action not in the answer key, let them — note it for debrief rather than correcting them mid-exercise.
- Time-box each inject to keep momentum; if discussion stalls, prompt with the listed discussion questions rather than pushing the story forward for them.

---

## Opening Brief (read aloud, Minute 0)

*"It's Sunday morning. You're the on-call security analyst for Randstrafe
Software. You open the alert dashboard for your once-daily weekend
review — standard process, since we don't run a 24/7 SOC. One item is
sitting near the top: a behavioral anomaly flag on a Marketing
Coordinator's account, timestamped yesterday afternoon. That's all you
know right now. What do you do first?"*

*(Facilitator: let the group ask questions. Expected first moves —
pulling the alert detail, checking who the user is, checking recent
sign-in history. Answer only what's directly asked, using the Facilitator
Answer Key below.)*

---

## Inject 1 — The Alert (Minute ~5)

**If asked what the alert says:** *"First-time device/user-agent
detected on an OWA session, 15:19 UTC yesterday. Source geography:
consistent-ish with the employee's known location, but the device
fingerprint has never been seen on this account before."*

**If asked about the employee:** *"Dana Whitfield, Marketing
Coordinator, standard user, no privileged roles. She's on approved PTO —
traveling in Lisbon, back August 10th."*

**If asked whether there was any prior alert on this account:** *"Yes —
a routine atypical-travel flag fired yesterday morning, 09:14 UTC, when
she first signed in from Lisbon. It was reviewed and closed as expected
travel at 09:20."*

**Discussion prompts (if the group needs a nudge):**
- Does the earlier, correctly-closed travel alert change how seriously you take *this* one? Should it?
- What's your process for confirming this is or isn't the same kind of false positive?

*(This is deliberately the moment the "already explained by travel"
narrative is strongest. Watch whether the group stops here or keeps
digging — that's the real test.)*

---

## Inject 2 — Digging Deeper (Minute ~20, triggered when the group asks for more detail on the session itself)

**If they pull the audit log:** *"There's a new inbox rule, created
15:31 UTC yesterday, forwarding anything containing 'invoice,' 'wire,'
or 'payment' to an external address Dana has never used before."*

**If they ask what else happened around that time:** *"Storage account
access — `stra-ops-assets`, a shared storage account. Dana has read access
from a past project. A batch of files was downloaded around 15:40–15:52."*

**Discussion prompts:**
- At what point in this inject does the group formally open a case? What severity do they assign, and why (Section 2.6)?
- Who gets notified right now, per Section 1.3/3.1 — and does anyone remember the Legal-escalation trigger fix from Section 2.7?

*(Expected: this is where severity gets assigned. Correct answer is SEV2
— confirmed compromised standard account with follow-on activity. Watch
for groups who jump to SEV1 out of caution — worth discussing in debrief
why that's not what the criteria say, without punishing the instinct.)*

---

## Inject 3 — The Complication (Minute ~35)

**If they ask what was in the downloaded files, or investigate the
storage account further:** *"One of the files is
`pipeline-deploy-config.json`. It contains a CI/CD service principal's
client ID and secret."*

**If they ask whether that credential was used:** *"Yes — the CI/CD
platform's auth log shows a sign-in with that credential at 16:00 UTC
yesterday, followed by pipeline and repository enumeration."*

**Discussion prompts:**
- Does this change the severity? (Trick question — walk through Section 2.6 and Section 5.2 as two separate axes, per the actual playbook logic.)
- Who needs to be looped in now that CI/CD is involved? Does the Executive Sponsor's threshold for involvement change?
- What's the contain-now-vs-observe call here (Section 3.6)? Has the group already acted, or are they still gathering information at this point?

---

## Inject 4 — Containment Decisions (Minute ~50)

**Prompt the group directly:** *"You have the full picture now. Walk me
through containment, step by step, right now — what do you actually do,
in what order?"*

**If they ask about Dana's laptop specifically:** *"She's traveling,
actively using the device for the rest of her trip. It's not
compromised in a way that's actively harming anything right now — the
theft already happened."*

**Discussion prompts:**
- Does the group correctly separate identity-layer containment (Path A, Section 3.3) from the CI/CD credential (Path C) from the endpoint question?
- What do they decide about Dana's laptop — image now regardless of her travel? Wait? This is a genuine judgment call with no single right answer — see what the group actually decides and why.
- Does anyone raise the evidence-preservation-before-disconnect requirement (Section 3.2)?

---

## Inject 5 — The Curveball (Minute ~65)

**Read aloud:** *"It's now Monday morning. A different analyst — not the
weekend on-call — notices something: this exact pattern (device
mismatch + inbox rule) happened once before, three months ago, on a
different account, and was closed as 'inconclusive, no further action.'
Nobody connected it to this case until now."*

**Discussion prompts:**
- Does this change anything about how this case gets closed?
- What does this say about the on-call alert routing recommendation the group may or may not have already proposed?
- Should this trigger reopening the old case?

*(This inject isn't in the original case file — it's designed to test
whether the group thinks about systemic pattern recognition, not just
this one incident. There's no "correct" resolution; the point is
whether the discussion happens at all.)*

---

## Debrief (Minutes 75–90)

Facilitator-led, structured around:
1. **What severity/timeline did the group actually produce**, compared to the real case file (`case-report-STRA-2026-0801-01.md`)? Where did it diverge, and was the divergence reasonable?
2. **Where did the group hesitate or disagree**, and why? (This is usually more valuable than where they agreed.)
3. **Did the on-call routing gap (Lessons Learned standing #6) come up organically**, or did the facilitator have to point it out? If it came up on its own, that's a strong signal the exercise worked.
4. **How did the group handle Inject 5?** — there's genuinely no scripted right answer; use this to gauge systemic thinking, not correctness.
5. Log any *new* findings from this session into a fresh Lessons Learned entry — a tabletop that doesn't produce at least one new finding probably wasn't hard enough.

---

## Facilitator Answer Key — Full Reference

*(For facilitator use only — this section reproduces the full timeline
from `scenario-timeline-STRA-2026-0801-01.md` for quick lookup during the
exercise. Don't read this to participants directly; paraphrase per the
injects above.)*

| Time | What actually happened |
|---|---|
| Aug 1, 09:14 UTC | Dana's legitimate sign-in from Lisbon, correctly flagged and correctly closed as false positive |
| Aug 1, 14:12 UTC | Phishing email delivered |
| Aug 1, 14:47 UTC | Infostealer executed on Dana's laptop |
| Aug 1, ~15:00 UTC | Session token harvested while she's away from her locked screen |
| Aug 1, 15:19 UTC | Token replayed from attacker infrastructure — no MFA fires |
| Aug 1, 15:31 UTC | Malicious inbox rule created |
| Aug 1, 15:40–15:52 UTC | Storage account accessed; CI/CD secret discovered |
| Aug 1, 16:00 UTC | CI/CD platform accessed with discovered credential |
| Aug 1, 16:05 UTC | Automated alert fires (queued for weekend review, not paged) |
| Aug 2, 08:20 UTC | Detection confirmed (~17.5 hr MTTD) |
| Aug 2, 09:20 UTC | Containment complete (identity + CI/CD layer) — MTTC ~1 hr |
| Aug 2, 09:30–14:00 UTC | Remote forensic imaging of Dana's laptop |
| Aug 4, 18:00 UTC | Return to production — MTTR ~56h 40m |

**Correct severity: SEV2** (Section 2.6 item 3 — confirmed compromised
standard account, follow-on activity, no privileged directory role
touched).

**CI/CD handling: full rebuild, not restore** (Section 5.2 — privileged
CI/CD access reached + confirmed actions-on-objective).

---

## Success Criteria

The exercise succeeded if, by the end:
- [ ] The group correctly assigned SEV2 and can articulate why (not SEV1, not SEV3)
- [ ] The group distinguished identity-layer, CI/CD-layer, and endpoint-layer containment as separate decisions
- [ ] At least one participant raised the evidence-preservation-before-disconnect requirement without being prompted
- [ ] The group's discussion of Dana's laptop showed genuine engagement with the real-world constraint (she's traveling), not just "rebuild it now" as a reflexive answer
- [ ] At least one new finding came out of Inject 5 that wasn't already in the existing Lessons Learned document
