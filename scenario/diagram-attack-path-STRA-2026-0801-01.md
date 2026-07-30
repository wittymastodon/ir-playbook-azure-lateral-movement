# Attack Path Diagram — Case STRA-2026-0801-01

> GitHub renders this natively — no export needed. Paste this file's
> content directly into a `.md` file (or embed the fenced block below
> into `scenario-narrative.md`) and it will render as a flowchart on
> GitHub, GitLab, and any Mermaid-aware viewer.

```mermaid
flowchart TD
    Z1[Legit sign-in from Lisbon 09:14 UTC] --> Z2{Reviewed against PTO calendar}
    Z2 -->|Correctly closed as false positive 09:20 UTC| Z3[No further action]

    subgraph P1[Initial Access]
        A1[Phishing email delivered 14:12 UTC] --> A2[Infostealer executed 14:47 UTC]
        A2 --> A3[Session token harvested approx 15:00 UTC]
    end

    subgraph P2[Credential Reuse]
        A3 --> B1[Token replayed from attacker infra 15:19 UTC]
        B1 --> B2{MFA challenge fires?}
        B2 -->|No, token replay bypasses it| B3[Authenticated session established]
    end

    subgraph P3[Lateral Movement]
        B3 --> C1[Mailbox and OneDrive enumerated 15:24]
        C1 --> C2[Malicious inbox rule created 15:31]
        C2 --> C3[Storage account accessed 15:40 to 15:52]
        C3 --> C4[CI/CD secret found in downloaded file]
    end

    subgraph P4[Actions on Objectives]
        C4 --> D1[CI/CD platform authenticated 16:00]
        D1 --> D2[Pipelines and repos enumerated]
    end

    subgraph P5[Detection and Response]
        D2 --> E1[Statistical alert fires 16:05 UTC]
        E1 --> E2[Weekend review queue, approx 17.5hr gap]
        E2 --> E3[Detection confirmed 08:20 UTC next day]
        E3 --> E4[Containment complete approx 1hr later]
    end
```

**Design notes, if you want to tweak it:**
- The `Z1→Z2→Z3` branch at the top is deliberately separate from the main
  chain — it's the correctly-handled false positive, not part of the
  attack. Keeping it visually disconnected reinforces that it was a
  different event, not step one of the compromise.
- `subgraph` blocks group nodes into the five phases — GitHub renders
  these as labeled boxes around their contents automatically.
- The `B2{...}` diamond is Mermaid's decision-node syntax — useful for
  the "why didn't MFA fire" moment, which is the technical crux of the
  whole case.
- If you want color-coded phases (e.g. attacker actions vs. responder
  actions), add a `classDef` block at the end and `class` assignments —
  GitHub supports Mermaid's styling directives, though rendering can vary
  slightly by theme/dark-mode. Kept plain here for maximum compatibility
  — style it further once you see how it looks in your actual repo.
