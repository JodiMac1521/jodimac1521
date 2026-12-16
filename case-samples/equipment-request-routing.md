# Campus equipment requests: Route the handoff, not just the message

**Decision work sample · Fictional operations exercise**

**The decision.** Start with a shared request view and clear ownership between the equipment desk and media lab. Use AI to suggest a desk only when the request text is ambiguous. Don’t promise a pickup until a person checks inventory.

## Where the handoff breaks

A student team requests a camera and a clip-on microphone for the same Friday shoot. The camera is at the equipment desk; the mic is at the media lab. Routing to either desk alone leaves half the kit unconfirmed. The problem to solve is a complete pickup, not an inbox cleared faster.

## The workflow

```mermaid
flowchart TD
    A["Request with items and pickup time"] --> B{"Single desk can fulfill the request?"}
    B -->|Yes| C["Send to that desk"]
    B -->|No or unclear| D["Coordinator checks both desks and can review an AI suggestion"]
    C --> E["Staff verify availability and confirm pickup"]
    D --> E
    E --> F["Requester gets one confirmation for the whole kit"]
```

## How I’d decide

Test three paths on the same invented requests: today’s inbox, a shared view with written routing rules, and that same view with AI suggestions. Use ordinary loans, multi-desk kits, and gear with ambiguous names. Compare complete-kit pickup by the promised time and how often a requester has to chase a second desk.

**Decision rule:** Use the shared view and written rules first. Keep the AI suggestion only if it improves complete pickups on ambiguous requests. It never confirms inventory or promises a pickup. No real campus or results are represented.
