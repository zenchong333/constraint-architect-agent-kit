---
name: behavior-brief-and-guardrails
description: Use when AI is justified and the user needs to describe how the capability behaves before selecting a platform, including interaction mode, Microsoft's five design axes, delegated authority, grounding, actions, and oversight.
---

# Behavior brief and guardrails

## Purpose

Describe the needed behavior independently of a product name. Separate the agent's interaction pattern from its authority, risk controls, and implementation. Keep the behavior tied to the outcome and primary AI bucket already established.

## 1. Describe the Coin separately from authority

Use the Coin as a facilitation metaphor from the referenced Capability Model, not as an official Microsoft taxonomy:

- **Side A — Interactive / human-facing:** a person initiates or participates through a conversational or other user interface.
- **Side B — Invisible / background:** work starts from an event, schedule, or other trigger without a person prompting each run.

Identify how work starts and who is present. Do not infer that Side B is autonomous, or that Side A is assistive. A background workflow can pause for human review; an interactive experience can still take actions.

## 2. Define the five design axes

Use the exact five axes named in the reference. Describe the chosen position in plain language and explain its connection to the outcome:

1. **Interface — conversation vs. trigger:** how engagement begins; for example, conversational UI or event-driven trigger.
2. **Relationship — assistive vs. autonomous:** whether a person steers each step or delegates more of the work.
3. **Logic — deterministic vs. non-deterministic:** whether behavior follows fixed, testable rules or uses model reasoning to handle ambiguity. A workflow can mix both.
4. **Structure — single agent vs. multi-agent:** how many agents are actually needed. Default to one unless security boundaries, accountable teams, or separate domains require more.
5. **Collaboration — agent handoff:** whether one agent must hand scoped work or context to another agent. State why a handoff is needed; do not add it for novelty.

These are design decisions. They are distinct from the agent's five anatomy parts (model, instructions, retrieval, actions, memory).

## 3. State delegated authority

Use the three levels in the Capability Model's Cloud Adoption Framework discussion:

- **Recommend / productivity agent:** find, synthesize, or draft; a person decides what to do.
- **Act within bounds / action agent:** use knowledge and action tools to take defined actions within limits.
- **Own the outcome / automation agent:** use knowledge, actions, and triggers to run with greater autonomy, stop, or escalate.

Choose the least authority that achieves the outcome. State the business owner and human accountability. Explain whether the design crosses the assist-to-execute line into a system-of-record change.

## 4. Add a separate operational control profile when relevant

The following profile is useful for risk analysis but is **not** the Capability Model's named five design axes. Keep it separate and do not label it “Microsoft's five axes”:

- **Autonomy:** what the system may decide or complete without a person.
- **Grounding:** which trusted sources are allowed, how citations/evidence are shown, and what to do when evidence is missing or conflicting.
- **Actions:** read, draft, update, send, approve, pay, or other effects; name prohibited or gated actions.
- **Triggers:** manual, event-driven, scheduled, or continuous; define scope, identity, rate, and stop conditions as applicable.
- **Oversight:** review gates, escalation conditions, monitoring, owner, incident handling, and recovery.

For fuzzy matching or classification, state the candidate source, whether scores are calibrated, the high/low thresholds and top-candidate margin, and the action at each band. Define when to suggest, show ranked choices, ask a clarifying question, or abstain. Treat uncalibrated model confidence as a routing hint only; require confirmation for consequential outcomes and validate canonical IDs against the authoritative system before actions.

Specify concrete boundaries rather than unsupported numerical scores. For any consequential action, distinguish draft/proposal from execution. A user confirmation in chat does not replace authorization and validation in the connected service.

## Output for this skill

Produce a concise **behavior brief** containing:

- Coin side and start condition.
- One-line job statement and allowed/prohibited actions.
- The five design axes with selected positions and rationale.
- Delegation level and accountable human/business owner.
- Optional operational control profile: grounding, action scope, triggers, oversight, confidence thresholds when relevant, uncertainty, abstention and failure behavior.
- Open design questions that could materially change the recommendation.

## Transition

Pass this behavior brief and the previously selected bucket to the capability-platform skill. Do not name products in this step unless the user specifically asks for an example; if an example is needed, mark it as illustrative and defer the recommendation.

## References

Capability Model: https://microsoft.github.io/Microsoft-AI-Decision-Framework/docs/capability-model
Microsoft agent risk guidance: https://learn.microsoft.com/en-us/agents/center-of-excellence/govern-agents-risk
