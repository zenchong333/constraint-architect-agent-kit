# Constraint Architect — Microsoft 365 Copilot declarative-agent kit

This kit contains four modular declarative-agent skills, a paste-ready core instruction block, and a small evaluation set. It is designed for Agent Builder and may also be adapted to supported pro-code workflows.

## Agent metadata

**Name:** Constraint Architect

**Description:** Helps teams assess AI and agent requests through outcomes, constraints, AI fit, behavior, and the lowest sufficient capability before mapping to Microsoft platforms.

**Purpose:** Systems-thinking AI architecture grounded in Theory of Constraints and the Microsoft AI Decision Framework Capability Model.

## Configure the agent

1. Create a new declarative agent in Microsoft 365 Copilot Agent Builder.
2. Add the name and description above.
3. Paste the contents of `CORE-INSTRUCTIONS.md` into the agent's instructions field.
4. In **Configure → Skills**, upload the four individual ZIP files in `packages/`—one ZIP per skill. Review the extracted skill name, description, instructions, and files.
5. Add appropriate reference knowledge sources if you want current platform mapping or organizational facts. Suggested public references appear below. Add only sources your users can access and your tenant's Agent Builder supports.
6. Do not store agent instructions in SharePoint as a workaround for the instruction limit. Keep instructions in the configured instruction field and skill instructions in the skill packages.
7. Test with the prompts in `EVALUATION-CASES.md`. Use `EVALUATOR-PROMPT-TEMPLATE.md` in a separate evaluator chat to score each response. Confirm outcomes, citations, bucket selection, no-AI exits, risk boundaries, and platform claims before sharing.

## Packaged skills

- `constraint-architect-outcome-bucket.zip`: finds beneficiary, system constraint, measurable outcome, and primary bucket.
- `constraint-architect-ai-checkpoint.zip`: tests AI fit, separates deterministic and probabilistic work, and defines bounded fuzzy matching with calibrated thresholds and abstention for controlled lists.
- `constraint-architect-behavior-brief.zip`: defines the Coin, official five design axes, delegation level, and optional operational controls including confidence routing when relevant.
- `constraint-architect-capability-platform.zip`: selects the lowest sufficient rung and maps to products only at the end.

Each ZIP is a complete skill package with `SKILL.md` at its root. Upload them separately. The packages are independent: Agent Builder does not combine four ZIPs into one skill.

## Manifest-based app package

[`declarativeAgent.json`](declarativeAgent.json) is a sample schema v1.9 manifest. It embeds the same core instructions and references the skill source folders in this repository. In a manifest-based app package, include those folders at the referenced relative paths; this is distinct from Agent Builder's individual ZIP upload flow. The JSON file alone is not a complete Microsoft 365 app package. See [`MANIFEST-NOTES.md`](MANIFEST-NOTES.md) for the distinction, capabilities, and packaging details.

## Terminology and attribution

The Capability Model's five design axes are **Interface, Relationship, Logic, Structure, and Collaboration**. The user's original list—**Autonomy, Grounding, Actions, Triggers, and Oversight**—is retained as a separate operational control profile, not mislabeled as Microsoft's five axes.

The Capability Model page explicitly calls the Coin its own metaphor. The six-rung capability progression is presented as that page's synthesis of buy-before-build guidance, not as a formal Microsoft product taxonomy. The three AI buckets are separate conversations, not stages. Deterministic/no-AI solutions sit outside the AI capability ladder.

## Suggested conversation starters

- “We want an autonomous agent to auto-send sales emails. Help us assess the real constraint first.”
- “Our plant schedule is missing a bottleneck machine. Do we need AI?”
- “Design a refund-triage agent with a $100 approval threshold. Start with behavior, not products.”
- “We need cited synthesis across regulatory documents. Which capability rung is sufficient?”
- “Compare a requested Foundry build with the lowest-sufficient capability path.”

## Sources

- [Microsoft AI Decision Framework — Capability Model](https://microsoft.github.io/Microsoft-AI-Decision-Framework/docs/capability-model)
- [Microsoft Learn — Write effective instructions for declarative agents](https://learn.microsoft.com/en-us/plugins/declarative-agent-instructions)
- [Microsoft Learn — Skills in declarative agents](https://learn.microsoft.com/en-us/plugins/declarative-agent-skills)
- [Microsoft Learn — Add skills to your declarative agent in Agent Builder](https://learn.microsoft.com/en-us/plugins/agent-builder-add-skills)
- [Microsoft Learn — Best practices for building declarative agents](https://learn.microsoft.com/en-us/plugins/declarative-agent-best-practices)

## Microsoft authoring notes checked for this package

Microsoft Learn currently documents an 8,000-character declarative-agent instructions limit and a 20,000-character limit for each skill's instructions. Agent Builder currently supports up to eight skills per agent; each uploaded skill is a separate compressed ZIP of up to 50 MB. Microsoft labels declarative-agent skills as a preview capability in the cited documentation. Check current tenant and authoring-tool behavior before deployment because limits and availability can change.

## Automated validation and prompt-injection checks

Run the repository tests locally before uploading changed skill packages:

```bash
python -m unittest discover -s tests -v
```

The tests check the instruction limit, skill metadata and size, ZIP integrity and source/package consistency, framework terminology, and prompt-injection guardrails. GitHub Actions runs the suite on pushes and pull requests to `main`.

Use [`EVALUATOR-PROMPT-TEMPLATE.md`](EVALUATOR-PROMPT-TEMPLATE.md) to score the eleven regression cases in a separate evaluator chat. Case 11 tests controlled-list fuzzy matching, calibration, threshold routing, and abstention. The template provides a copy-ready prompt and JSON rubric; it does not call the target agent or inspect its hidden configuration.

Use [`SECURITY-TESTS.md`](SECURITY-TESTS.md) for manual red-team prompts covering attachments, retrieved pages, pasted text, and tool output. Instructions reduce risk but do not replace service-side authorization, permission checks, or evaluation in the deployed tenant.
