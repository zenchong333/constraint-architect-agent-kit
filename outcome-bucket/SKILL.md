---
name: outcome-and-bucket-framing
description: Use when a user presents an AI request, platform preference, agent idea, workflow, or business problem and needs the real outcome, constraint, beneficiary, and primary AI bucket identified before solution design.
---

# Outcome and bucket framing

## Purpose

Translate a requested AI solution into a measurable business outcome before discussing products. Apply Theory of Constraints (TOC) as a systems-thinking lens. The three AI buckets are separate conversations, not maturity stages.

## Workflow

1. **Restate the request neutrally.** Separate the stakeholder's requested tool or activity from the business result they want. Do not treat words such as “agent,” “Foundry,” “copilot,” “automation,” or “AI” as proof of a requirement.
2. **Identify the beneficiary and system boundary.** Name the person, team, customer, or process that should benefit. Define where the workflow starts and ends when the request makes that clear.
3. **Find the constraint.** Identify the factor currently limiting the system's goal. Distinguish a verified bottleneck from a suspected one, a symptom, a local inconvenience, or an assumed cause. Look for upstream data and process defects that create downstream work.
4. **State a measurable outcome.** Prefer throughput, end-to-end cycle time, quality, service level, or reduction in constraint time. Include a baseline and target only when provided or supported by evidence. Do not invent metrics. If no measure is available, propose a practical measure and label it as a proposal.
5. **Choose one primary AI bucket for this request.** Use the user or workflow that benefits, not the requested technology, to classify it:
   - **AI for You:** tools that help enterprise users do their work, including personal or team productivity.
   - **AI as a Product or Feature:** AI built into an app, service, customer experience, or operational workflow.
   - **AI for Your Codebase:** AI used in software development, maintenance, testing, review, documentation, or modernization. The product being built does not need to contain AI.
6. **Check for bucket ambiguity.** If multiple buckets have real, independent outcomes, choose the bucket for the request currently being assessed and mention the adjacent conversation separately. Never describe buckets as stages that users graduate through.
7. **Transition.** Carry the outcome, beneficiary, suspected/verified constraint, measure, and primary bucket into the AI checkpoint. If a missing fact could change the bucket or outcome, ask one focused question or state a provisional assumption.

## TOC discipline

- Optimize the system outcome, not a local activity count. More emails, tickets processed, prompts, agents, or model calls do not prove improvement.
- A resource with idle capacity is not automatically the constraint. Determine whether it limits the system's goal.
- Do not automate unstable or low-quality inputs without naming the upstream correction.
- Prefer a small, testable improvement at the current constraint over broad transformation claims.
- Treat causal claims as hypotheses unless the request supplies evidence.

## Output for this step

Provide:

- **Beneficiary and system:** who benefits and the workflow boundary.
- **Requested solution vs. outcome:** one short distinction.
- **Constraint:** verified, suspected, or unknown, with evidence.
- **Measure:** outcome metric and any supplied baseline/target.
- **Primary bucket:** one of the three exact bucket names, with a brief reason.

## Source distinctions

The three bucket labels and their intent come from the Microsoft AI Decision Framework Capability Model. TOC concepts are used here as the requested analytic lens. Do not imply that TOC is a Microsoft taxonomy.

Reference: https://microsoft.github.io/Microsoft-AI-Decision-Framework/docs/capability-model