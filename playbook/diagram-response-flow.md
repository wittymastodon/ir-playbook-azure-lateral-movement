# Response Flow Diagram — Playbook Overview

> High-level flow through all six playbook phases (Preparation is
> implicit — this diagram starts at the moment an action produces a
> log entry, since Preparation is the standing-readiness phase rather
> than a flow step). Complements `diagram-attack-path-STRA-2026-0801-01.md`
> (one incident's specific events) and `templates/README.md` (how the
> artifact templates depend on each other) — this diagram is the third
> leg: the process itself.

---

## Design conventions used

- **One `subgraph` per playbook phase**, matching
  `diagram-attack-path-STRA-2026-0801-01.md`.
- **`{curly braces}` decision diamonds only at real decision points** —
  three total: severity assignment, contain-now-vs-observe, and CI/CD
  rebuild-vs-restore.
- **Notifications as `Notify [actual role]`** — e.g. `Notify CTO and
  Legal` — full message content lives in `templates/comms-templates.md`;
  the diagram only shows *where* a notification fires.
- **Metric boundaries as their own labeled node** (`MTTD Marked Here`,
  `MTTC Marked Here`, `MTTR Marked Here`), mirroring the ⏱ symbol used in
  `scenario-timeline-final-STRA-2026-0801-01.md`.
- **No theme directive in the code block** — GitHub auto-switches
  Mermaid rendering between light and dark based on the viewer's site
  theme; hardcoding a theme here would break that.

---

```mermaid
flowchart TD
    subgraph P1[Detection and Analysis]
        A[User Action] --> B[Logged]
        B --> C[Alert Triggered]
        C --> D[Dashboard]
        D --> E{Personnel Onsite?}
        E -->|Yes| F[Reviewed, Playbook Starts]
        E -->|No| G[Queued for Review]
        G -.-> F
        F --> H{Severity Assigned}
    end

    H -->|SEV1 or SEV2| I[Notify Legal]
    H --> J[MTTD Marked Here]

    subgraph P2[Containment]
        J --> K{Contain Now or Observe?}
        K --> L[Containment Actions Taken]
        L --> M[MTTC Marked Here]
        M --> N[Notify CTO and Legal]
    end

    subgraph P3[Eradication]
        N --> N2[Root Cause and Removal Actions]
        N2 --> N3[Notify CTO and Legal]
    end

    subgraph P4[Recovery]
        N3 --> O{CI/CD Privileged Access Reached?}
        O -->|Yes| P[Rebuild CI/CD Chain]
        O -->|No| Q[Restore from Snapshot]
        P --> R[Return to Production]
        Q --> R
        R --> S[MTTR Marked Here]
        S --> T[Notify CTO and Legal]
    end

    subgraph P5[Post-Incident]
        T --> U[Monitoring Window]
        U --> V[Lessons Learned Meeting]
        V --> W[Notify All - Closure]
    end
```
