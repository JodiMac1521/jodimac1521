# Work Simplr: More scopes without handing off the bottleneck

**Product and operations case study · Real pilot**

**The decision.** I built AI-assisted drafting into intake, but kept the delivery commitment with the account manager. A missing deadline stopped the scope. A deadline written down still had to be checked against what the team could actually deliver.

[Download the one-page V2 PDF](./work-simplr-scoping-v2.pdf)

## A deadline is not a delivery plan

**Illustrative brief:** Test onboarding with 12 students by Friday. The client won’t have a working build until Thursday. Friday is a real date, but the account manager still needs to check recruiting, access, and time to review the findings. The options are to test a smaller slice or move the date. Nothing gets promised until the client and account manager agree.

## The workflow

```mermaid
flowchart TD
    classDef default fill:#fff0e3,stroke:#e79956,color:#142b42,rx:8,ry:8;
    A["Client conversation and handoff"] --> B["AI drafts a scope"]
    B --> C{"Deadline explicit?"}
    C -->|No| D["Ask the client and hold the scope"]
    D --> B
    C -->|Yes| E{"Account manager: feasible?"}
    E -->|No or unclear| F["Clarify or renegotiate"]
    F --> B
    E -->|Yes| G["Approve scope for delivery"]
```

## What changed

- **Before:** Incomplete requests consumed scoping time, and a polished draft could make an unresolved detail look settled.
- **After:** The AI drafted the scope. The deadline check surfaced a specific gap rather than asking the reviewer to rediscover it. The account manager confirmed feasibility before any commitment.
- **Observed in the pilot:** Weekly scoping capacity went from **6 to 36 scopes**. That is a scoping measure, not a claim about projects shipped, margins, or client outcomes.

**What I’d watch next:** Reviewer minutes per scope and the share reopened after approval. If faster drafting pushes more work downstream, the intake change hasn’t fully solved the bottleneck.
