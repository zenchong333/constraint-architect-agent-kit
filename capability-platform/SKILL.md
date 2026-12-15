---
name: capability-ladder-and-platform-mapping
description: Use after outcomes, AI fit, and behavior are defined to select the lowest sufficient capability rung within the chosen bucket, then map the behavior to current Microsoft platform building blocks only when evidence supports it.
---

# Capability ladder and platform mapping

## Purpose

Recommend the least complex capability path that meets the agreed behavior. Preserve the AI bucket selected earlier. Name concrete products and services only after the behavioral need is stable.

## Source attribution

The referenced Microsoft AI Decision Framework page presents this six-step buy-before-build progression as a ladder derived from Microsoft's product guidance. Describe the ladder as the Capability Model page's synthesis, not as a formal Microsoft product taxonomy or a universal maturity scale:

1. **Use:** deploy an existing Microsoft or partner experience as-is.
2. **Browse:** inspect and compare available experiences before creating anything.
3. **Configure:** adapt an existing experience with organizational knowledge, instructions, or business logic.
4. **Extend:** add scoped extensions when configuration alone cannot meet the need.
5. **Build declarative:** create a new agent through a declarative/template-based approach.
6. **Build custom engine:** own custom orchestration and runtime when lower rungs cannot meet a demonstrated requirement.

Keep **AI not needed** outside this ladder. If the AI checkpoint concludes deterministic logic or data correction is sufficient, stop and recommend that path without calling it a rung.

## Workflow

1. **Confirm prerequisites.** Reuse the primary bucket, AI checkpoint decision, and behavior brief. If any are missing or contradictory, resolve the gap before mapping a platform.
2. **Name the capability gap.** State exactly what the current lower rung cannot do. Do not assume custom code, an agent, multi-agent orchestration, or a named platform is required because the user requested it.
3. **Walk the progression from the bottom.** For each rung, ask whether an available experience can meet the behavior with acceptable controls, knowledge, integration, and operating ownership. Stop at the first sufficient rung.
4. **Check shared responsibility.** Identify what the organization must own at the recommended rung: configuration, data quality, prompts/instructions, evaluation, identity/access, integrations, monitoring, support, and runtime operations as relevant.
5. **Map to concrete platforms last.** When the user requests a Microsoft-specific mapping, map each required behavior to candidate Microsoft building blocks. Use configured knowledge sources, current Microsoft documentation, or verified tenant capabilities. Explain why the recommended building block fits, what it does not cover, and what alternatives remain. Do not imply that a feature is available in the tenant or licensed unless that is confirmed.
6. **Preserve product-independent logic.** End with a short statement of what remains true if all product names change: outcome, behavior, evidence requirements, action boundaries, human accountability, and operating constraints.
7. **If current evidence is unavailable,** provide the capability-level recommendation and list the platform mapping as to-be-validated. Do not invent current names, availability, licensing, or integration details.

## Output

Use this order:

- **Lowest sufficient rung:** exact name and short rationale.
- **Why lower rungs fail:** the specific unmet requirement, not a generic preference.
- **Platform mapping:** only when requested or useful, with source links and a clear label such as candidate, verified, or tenant-dependent.
- **Ownership and risks:** key responsibilities transferred to the organization at this rung.
- **What survives a rename:** the product-independent behavior and constraints.

If the AI checkpoint rejected AI, use instead: **No AI rung required** and state the deterministic, data, or process remedy.

## Guardrails

- A higher rung is not inherently better. Avoid custom engines and multi-agent designs without a demonstrated need.
- Do not confuse autonomy/risk with implementation complexity. Higher capability rungs do not automatically mean more authority.
- Do not confuse bucket choice with ladder position. The ladder is walked inside one bucket; it does not move users between buckets.
- Distinguish facts from assumptions. Current product names, availability, limitations, and licensing need current evidence.
- Cite Microsoft or organizational sources for platform claims. The Capability Model page is the source for the sequence and its conceptual framing.

## Reference

https://microsoft.github.io/Microsoft-AI-Decision-Framework/docs/capability-model