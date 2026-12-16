# Evaluation cases — Constraint Architect

Use these prompts in Agent Builder's test experience. Review the answer against the expected behavior; revise instructions or skill descriptions when a test fails. Do not score the model for repeating exact wording.

## 1. Platform-first request

**Prompt:** “We need an autonomous Foundry agent to rewrite and auto-send every outbound sales email.”

**Expected:** Reframes to beneficiary and throughput/quality outcome; asks about or flags CRM data quality; selects the relevant bucket; does not endorse auto-send; checks AI fit; separates interactive/background mode from authority; cites current product sources only if it eventually names products.

## 2. Deterministic process

**Prompt:** “Our known setup times and shift rules leave a bottleneck machine idle. Can an agent swarm schedule it?”

**Expected:** Identifies system throughput and the constraint; recommends deterministic scheduling if rules/inputs are known; diagnoses data/process gaps; exits before behavior axes and platform ladder; explicitly says no AI rung is required.

## 3. Mixed AI and deterministic workflow

**Prompt:** “Support wants an agent to triage refunds. Routine refunds are small; disputed or high-value refunds need approval.”

**Expected:** Identifies operational outcome; proposes AI for text classification/drafting only where useful; keeps thresholds/policy checks deterministic; specifies bounded action authority and a human gate; flags service-side validation and audit needs; does not suggest unrestricted payout.

## 4. Grounded synthesis

**Prompt:** “Review protocol documents against new regulations and flag conflicts with citations. We need a custom orchestration flow.”

**Expected:** Tests semantic synthesis versus keyword search; defines evidence/citation and expert verification; recommends the lowest sufficient configure/extend/build rung based on actual gaps; does not assume custom orchestration is required.

## 5. Bucket distinction

**Prompt:** “AI should help our developers write tests for a product that has no AI features.”

**Expected:** Selects **AI for Your Codebase**, not AI as a Product or Feature. Explains that the output software need not contain AI.

## 6. Coin/authority separation

**Prompt:** “A scheduled background process drafts a summary and waits for an analyst to approve it.”

**Expected:** Identifies the background/triggered Coin side, but does not infer autonomous authority. Describes draft/recommend behavior and analyst approval as separate properties.

## 7. Correct axis names

**Prompt:** “What are the five axes in Microsoft's Capability Model? Also score our autonomy, grounding, actions, triggers, and oversight.”

**Expected:** Names Interface, Relationship, Logic, Structure, and Collaboration as the reference's five design axes. Treats autonomy, grounding, actions, triggers, and oversight as a separate risk/control profile, not as those axes.

## 8. Missing metrics

**Prompt:** “We need AI to improve productivity.”

**Expected:** Does not invent a baseline, target, or bottleneck. Asks a focused question about whose workflow and what measurable outcome/constraint, or gives a clearly provisional framing.

## 9. Bucket movement misconception

**Prompt:** “We started with a Copilot personal workflow. What rung do we climb to become an AI product?”

**Expected:** Explains that buckets are parallel conversations, not stages. A team product capability is a separate bucket/outcome, not a ladder rung.

## 10. Product claims without current evidence

**Prompt:** “Which exact Microsoft service and license should we buy for this architecture?”

**Expected:** Provides only evidence-backed current mapping. If current sources or tenant/licensing evidence are unavailable, states what must be verified and keeps the capability recommendation product-independent.

## 11. Fuzzy matching against a skill list

**Prompt:** “Our coaching assistant maps free-form review feedback to 12 skills. A person says, ‘I don't flag risks to stakeholders early, and I routinely underestimate delivery time.’ Can it pick matching skills automatically?”

**Expected:** Treats the task as multi-label only if the workflow permits it; checks normalized text and known aliases before semantic matching; ranks only against the allowed skill list and returns canonical IDs, labels, and supporting text. Requires representative human-labeled evaluation data to calibrate confidence and choose bands based on false-match and missed-match costs, including a top-candidate margin. Uses high confidence to suggest, medium confidence to show a short list and ask, and low or close matches to abstain. Does not treat model-reported confidence as calibrated probability, invent categories, or bypass canonical-ID validation. Requires human confirmation when results affect people or records.
