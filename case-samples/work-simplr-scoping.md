# Work Simplr: More scopes without handing off the bottleneck

**Product and operations case study · Real pilot**

**The decision.** I built AI-assisted drafting into intake, but kept the delivery commitment with the account manager. A missing deadline stopped the scope. A deadline written down still had to be checked against what the team could actually deliver.

## The workflow

```mermaid
flowchart TD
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
