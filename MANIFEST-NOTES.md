# Declarative agent manifest notes

`declarativeAgent.json` is a sample Microsoft 365 Copilot declarative-agent manifest using schema `v1.9`. It embeds the repository's core instructions and references each included skill directory through `agent_skills`.

## Package paths

The `agent_skills[].folder` values are relative to the manifest. The app package must include the matching directories and each directory's `SKILL.md`:

```text
declarativeAgent.json
outcome-bucket/SKILL.md
ai-checkpoint/SKILL.md
behavior-brief/SKILL.md
capability-platform/SKILL.md
```

This manifest's folder references are not the same as the individual Agent Builder skill-upload ZIP workflow. For Agent Builder, upload the four ZIPs in `packages/` individually. For a manifest-based app package, include the skill directories at the paths referenced by the manifest and follow the current Microsoft 365 app packaging/deployment guidance. This JSON file alone is not a complete Microsoft 365 app package.

## Capabilities and assumptions

- The sample enables `WebSearch` and restricts its configured sites to `learn.microsoft.com` and `microsoft.github.io` for current framework/platform evidence.
- It does not enable SharePoint/OneDrive, Teams, email, API actions, MCP actions, or write-capable integrations. Add only sources and actions needed by the deployment scenario.
- `discourage_model_knowledge` is set to `true` to favor configured grounding for product claims. This setting does not replace source-quality testing and may need adjustment if evaluation shows it limits responses that should rely on the agent's configured instructions and user-provided facts.
- `default_response_mode` is `Auto`. Users can change their response mode in supported experiences.
- Conversation starters are examples and can be adapted for the target audience.
- The disclaimer asks users to validate current licensing, availability, permissions, and controls in their tenant.

## Validation

The repository's Python tests parse this JSON, check the schema version and required fields, and verify every referenced skill folder exists inside the repository. For source-level diagnostics against Microsoft's current schema, Microsoft documents `wiqd agent validate --mode source`; validating a built package is a separate step and can require sign-in.

Reference: [Declarative agent schema 1.9](https://learn.microsoft.com/en-us/microsoft-365-copilot/extensibility/declarative-agent-manifest-1.9).